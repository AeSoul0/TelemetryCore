# Architettura di Sistema — Funzionamento Dettagliato

> Documento di riferimento per il design di TelemetryCore come nodo di controllo
> di dispositivi elettrici domestici, con accesso remoto via MQTT, gateway
> wireless e supervisione umana (human-in-the-loop, zero-trust).

---

## 1. Principi fondamentali

Il sistema adotta una **separazione della fiducia su tre livelli**. Ogni livello
ha un ruolo esclusivo e nessun livello può assumerne le funzioni di un altro:

| Livello | Ruolo | Dispositivo |
|---|---|---|
| **DECIDERE** | Policy, autenticazione, approvazioni, audit | Agente AI / App + operatore umano |
| **TRASPORTARE** | Collegamento fisico tra rete e nodo di controllo | ESP32 (gateway wireless) |
| **ESEGUIRE** | Controllo reale, validazione, blocco fisico | STM32G431RB |

Principi non negoziabili da cui discende tutto il resto:

1. **Il microcontrollore non conosce internet.** Lo STM32 non implementa MQTT,
   TLS né alcun protocollo di rete: vede solo una UART con un protocollo
   comando/risposta. La superficie d'attacco sul nodo di campo è minima.
2. **Il link seriale è considerato non fidato.** Ogni frame ricevuto viene
   autenticato, validato e rifiutato in caso di dubbi. Il CRC protegge dai bit
   corrotti; l'HMAC protegge da mittenti non autorizzati.
3. **La sicurezza fisica è enforced localmente.** I limiti di sicurezza
   (temperature massime, duty massimo, interblocchi) sono compilati nel
   firmware e non possono essere superati da alcun comando remoto.
4. **Lo stato pubblicato è sempre lo stato reale.** Ogni comando produce una
   lettura di conferma dall'hardware, mai un riscontro presunto.

---

## 2. Vista d'insieme

```mermaid
flowchart TB
    subgraph L1["INTERNET — ZONA FIDATA"]
        A["Agente AI / App<br/>policy zero-trust · human-in-the-loop<br/>audit log"]
        H["Operatore umano<br/>ACCETTA / RIFIUTA<br/>azioni significative"]
        B["Broker MQTT<br/>TLS :8883 · certificati · ACL per topic"]
    end

    subgraph L2["GATEWAY"]
        E["ESP32<br/>client MQTT ⇄ bridge seriale<br/>nessuna logica di controllo"]
    end

    subgraph L3["NODO DI CONTROLLO"]
        S["STM32G431RB<br/>whitelist · HMAC · limiti fisici<br/>fail-safe · watchdog · FreeRTOS"]
    end

    subgraph L4["CAMPO"]
        SEN["Sensori I²C<br/>temperatura / consumi"]
        REL["Relè + optoisolatori<br/>carichi 230 V · interlock hardware"]
    end

    A <-- "MQTT (TLS)" --> B
    H --> A
    B <-- "sottoscrizioni / pubblicazioni" --> E
    E <-- "UART 3,3 V<br/>framing + CRC + HMAC" --> S
    S <-- "I²C" --> SEN
    S --> "GPIO isolato" --> REL
```

La linea di confine della fiducia attraversa il link WiFi/TLS: tutto ciò che
sta sopra (broker, agente, approvazioni) appartiene al dominio dove vive la
complessità software; tutto ciò che sta sotto riceve input potenzialmente
ostile e valida ogni elemento.

---

## 3. Protocollo seriale STM32 ⇄ ESP32

### 3.1 Frame

Il protocollo è simmetrico: sia comandi sia risposte usano lo stesso formato
binario a lunghezza fissa nel header.

```
┌──────┬─────────┬──────┬─────────────────┬─────────┐
│ SYNC │ SEQ     │ LEN  │ PAYLOAD         │ HMAC    │
│ 0xA5 │ uint16  │ uint8│ ≤ 64 byte       │ 4 byte* │
└──────┴─────────┴──────┴─────────────────┴─────────┘
```

- **SYNC** (1 byte): `0xA5`, sincronizzazione di frame.
- **SEQ** (2 byte): contatore anti-replay a incremento continuo, mai riavvolto
  durante il funzionamento. Un frame con `SEQ ≤` ultimo accettato → scartato.
- **LEN** (1 byte): lunghezza del payload (0–64).
- **PAYLOAD**: comando o risposta in formato testo strutturato (§3.2).
- **HMAC** (4 byte): HMAC-SHA256 troncato su `SEQ + LEN + PAYLOAD`, chiave
  condivisa provisionata in fase di installazione (§7). Un frame senza HMAC
  valido è scartato silenziosamente e contatore di errori incrementato.

\* Troncamento a 32 bit: sufficiente per un link punto-punto con replay
protezione, mantenuto il costo computazionale minimo sul Cortex-M4.

### 3.2 Comandi (whitelist hard-coded)

Il firmware accetta **esclusivamente** i comandi della tabella seguente.
Qualsiasi payload fuori tabella produce `NACK UNKNOWN_CMD`.

| Comando | Payload richiesta | Payload risposta | Range validato |
|---|---|---|---|
| `GET <channel>` | `GET TEMP` | `ACK TEMP <valore>` | canale esistente |
| `SET <out> <val>` | `SET LIVING1 ON` | `ACK LIVING1 ON` + conferma lettura | uscita esistente, valore in range |
| `GET ALL` | `GET ALL` | `ACK ALL <stato completo>` | — |
| `SET LIMIT <ch> <v>` | `SET LIMIT HEATER 55` | `ACK LIMIT HEATER 55` | mai oltre il limite fisico compilato |
| `HB` | `HB <seq gateway>` | `HB ACK` | — |
| `VERSION` | `VERSION` | `ACK VERSION <sw> <hw>` | — |

Regole di validazione applicate **in ordine**, prima dell'esecuzione:

1. HMAC valido — altrimenti scarto silenzioso.
2. `SEQ` fresco — altrimenti scarto + log.
3. Comando in whitelist — altrimenti `NACK`.
4. Parametri entro range fisico — altrimenti `NACK OUT_OF_RANGE`.
5. Autorità sufficiente (§4) — altrimenti `NACK DENIED`.

### 3.3 Heartbeat e fail-safe

- L'ESP32 invia `HB` ogni **2 s**; lo STM32 risponde.
- Lo STM32 dichiara **link down** dopo **6 s** senza frame validi (non solo
  heartbeat: qualsiasi traffico valido dimostra il link attivo).
- All'atto del link down, ogni canale passa al suo **stato sicuro definito in
  compilazione** (`SAFE_OFF` per carichi termici/motori, `KEEP` per luci, con
  timeout di permanenza), e pubblica su `home/state/#` il motivo
  `LINK_LOST`.
- Il link si ri-sincronizza da solo al ritorno dei frame validi: nessun
  intervento manuale richiesto.

---

## 4. Gerarchia di autorità

I comandi concorrenti vengono risolti con una **priorità esplicita e fissa**,
verificata dal firmware prima di ogni esecuzione:

| Priorità | Sorgente | Esempio | Può essere sconfitta da |
|---|---|---|---|
| 1 | **Sicurezza fisica** | limite temperatura superato, interlock aperto | nulla — veto assoluto |
| 2 | **Manuale locale** | input fisico/pulsante sul quadro | solo priorità 1 |
| 3 | **Fail-safe** | link down → stato sicuro | priorità 1 e 2 |
| 4 | **Agente remoto** | comando MQTT → UART | priorità 1, 2, 3 |

Conseguenze progettuali:

- Un comando dell'agente su un canale in override manuale riceve
  `NACK DENIED MANUAL_OVERRIDE`, e l'agente lo riporta all'operatore invece di
  riprovare.
- Il veto di sicurezza (priorità 1) non genera `NACK`: genera un **evento
  forzato** su `home/state/#` con flag `SAFETY_VETO`, perché l'operatore deve
  saperlo indipendentemente da chi ha chiesto l'azione.

---

## 5. Mappatura MQTT

| Topic | Direzione | Contenuto |
|---|---|---|
| `home/{stanza}/{dispositivo}/set` | agente → gateway → STM32 | comando (inoltrato solo dopo eventuale approvazione) |
| `home/{stanza}/{dispositivo}/state` | STM32 → gateway → agente | stato **reale** letto dall'hardware |
| `home/{stanza}/{dispositivo}/event` | STM32 → gateway → agente | eventi: `SAFETY_VETO`, `LINK_LOST`, `LINK_RESTORED` |
| `home/system/link` | gateway → agente | salute del gateway stesso (LWT) |

- Il **Last Will and Testament** del gateway su `home/system/link` dichiara
  l'offline del ponte a tutti i sottoscrittori.
- L'**allarme indipendente** (§6) copre il caso in cui sia il gateway che il
  topic LWT non siano raggiungibili.

---

## 6. Rilevamento offline e canale di allarme

Il sistema distingue tre livelli di degrado, ciascuno con notifica dedicata:

1. **STM32 offline** — il gateway non riceve risposte: pubblica su
   `home/system/link` lo stato `NODE_UNREACHABLE` e tenta il recupero seriale.
2. **Gateway offline** — il LWT del broker avvisa gli abbonati.
3. **Intero canale offline** (broker o rete giù) — l'agente esegue un
   *watchdog esterno*: se non riceve stati freschi entro la finestra attesa,
   notifica l'operatore su un canale fuori dal sistema (email/push), che non
   dipende dal broker stesso.

Nessuno di questi casi modifica i carichi oltre al fail-safe già descritto:
l'allarme informa, non agisce.

---

## 7. Ciclo di vita dei segreti

| Segreto | Dove vive | Generazione | Rotazione |
|---|---|---|---|
| Chiave HMAC del link seriale | firmware STM32 + gateway | generata in installazione, mai in rete | ruotata a ogni aggiornamento firmware firmato |
| Certificato client gateway | ESP32 (secure element o flash crittata) | CA interna del sistema | 12 mesi o revoca immediata su compromissione |
| Credenziali broker | broker (ACL) | amministratore | su evento |

Regole:

- Nessun segreto è mai trasmesso sul link seriale o sui topic.
- La **revoca** di un certificato gateway invalida immediatamente tutte le
  sottoscrizioni e pubblicazioni del dispositivo revocato.
- La chiave HMAC viene scritta in flash STM32 in una pagina dedicata durante
  la provisionatura, mai letta via debug dopo la chiusura (protezione RDP).

---

## 8. Aggiornamento firmware (OTA per lo STM32)

Lo STM32 riceve aggiornamenti **attraverso lo stesso gateway**, senza mai
esporsi alla rete:

1. L'immagine firmware viene **firmata** (Ed25519) dal processo di build; la
   chiave di verifica è nella parte immutabile del bootloader.
2. Il gateway riceve il file via MQTT/HTTPS, lo spezzetta in frame `DFU_DATA`
   autenticati con HMAC (stesso protocollo seriale).
3. Lo STM32 scrive l'immagine nel **bank B** della flash mentre il bank A
   continua a eseguire il firmware attivo (read-while-write).
4. Al riavvio, il bootloader verifica la firma del bank B: se valida, lo
   promuove attivo; se corrotta, resta (o ritorna) sul bank A.
5. Rollback automatico se il nuovo firmware non dichiara "sano" entro il
   primo watchdog window.

> Su STM32G431RB (128 KB) i due bank sono da 64 KB: sufficienti per il
> footprint previsto (~25–45 KB). Su varianti maggiori (G474RE, 512 KB) la
> stessa logica scala senza modifiche.

---

## 9. Interblocchi hardware (livello 230 V)

La protezione del carico non si basa mai solo sul firmware. Il quadro di
potenza integra, come parte dell'architettura:

- **Relè modulari certificati** per la corrente nominale del carico, con
  optoaccoppiatore tra GPIO e bobina.
- **Magnetotermico dedicato per canale** (o gruppo): un corto sul carico non
  coinvolge gli altri canali.
- **Interruttore manuale di Override** per canale: posizione fisica che
  disconnette il relè dal firmware (priorità 2 della §4, realizzata in rame).
- **Interblocchi passivi**: es. contatto termico in serie alla bobina del
  relè del riscaldatore — apre il carico anche con lo STM32 bloccato.

Il firmware rileva lo stato di questi dispositivi dove possibile (ingressi di
feedback) e li pubblica, ma la loro azione è autonoma.

---

## 10. Footprint previsto su STM32G431RB

| Componente | Flash | RAM |
|---|---|---|
| FreeRTOS + HAL | ~25 KB | ~6 KB |
| Stack di rete (nessuno) | 0 | 0 |
| Protocollo seriale + HMAC + whitelist | ~5 KB | ~1 KB |
| Pipeline task e code (già in TelemetryCore) | ~5 KB | ~3 KB |
| Bootloader dual-bank + verifica firma | ~8 KB | <1 KB |
| **Totale stimato** | **~43 KB / 128 KB (34%)** | **~10 KB / 32 KB (31%)** |

Margine residuo sufficiente per l'evoluzione prevista (più canali, logging,
eventuali sensori aggiuntivi) senza cambio di hardware.

---

## 11. Riepilogo delle responsabilità

```
AGENTE (decide)        GATEWAY (trasporta)         STM32 (esegue e blocca)
├─ policy zero-trust   ├─ MQTT ⇄ seriale           ├─ whitelist comandi
├─ human-in-the-loop   ├─ LWT e salute link        ├─ HMAC + anti-replay
├─ audit log           ├─ frame HMAC               ├─ limiti fisici
├─ notifiche fuori     ├─ retry e sincronizzazione ├─ fail-safe link down
│  dal sistema                                     ├─ bootloader firmato
└─ watchdog esterno    └─ nessuna decisione        └─ watchdog + veto sicurezza
```

Nessun componente può fare ciò che spetta a un altro: questo è il vincolo che
rende il sistema verificabile pezzo per pezzo e aggiornabile senza rimettere
in discussione il resto.
