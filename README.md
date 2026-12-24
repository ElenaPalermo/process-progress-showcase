# Process Progress — Case Study

**Process Progress** è la piattaforma web aziendale di una software house specializzata in automazione dei processi
di business, agenti IA, modelli linguistici locali e basi di conoscenza (RAG). Il progetto comprende il sito
istituzionale con un modulo di raccolta richieste e l'intera infrastruttura di produzione, progettata per evolvere
in una piattaforma: area clienti, consulente IA, demo di agenti e base di conoscenza.

> Stato: prima versione (MVP) completata e in fase di verifica tecnica in ambiente chiuso con dati fittizi.

---

## Problema e Soluzione

**Problema.** Un'azienda che propone soluzioni di IA "on-premise" deve presentare servizi complessi in modo chiaro
e, allo stesso tempo, dimostrare con la propria infrastruttura la stessa attenzione alla sicurezza e alla protezione
dei dati che promette ai clienti. Servono un canale affidabile per ricevere richieste dai potenziali clienti e
processi di pubblicazione che impediscano di mettere online contenuti non approvati.

**Soluzione.**
- Sito multipagina veloce e accessibile, con contenuti separati dal codice e un flusso di approvazione dei testi.
- Modulo di contatto con validazione lato server, protezione anti-spam e notifiche asincrone.
- Architettura a zone isolate: il sito pubblico non ha accesso ai sistemi interni né ai dati dei clienti.
- Infrastruttura di produzione containerizzata, senza privilegi di root, con backup cifrati, verifica automatica
  del ripristino, monitoraggio e strumenti di manutenzione con permessi limitati.
- Principi di Privacy by Design: minimizzazione dei dati, tempi di conservazione definiti, log senza dati personali.

---

## Funzionalità e Moduli principali

### Sito pubblico (frontend)
- Pagine: Home, Servizi (cinque aree con modello di pagina condiviso), Tecnologie, Prodotti e soluzioni,
  Chi siamo, Contatti, Informativa privacy.
- Design system proprietario: tema chiaro predefinito e tema scuro alternativo, token semantici di colore,
  conformità WCAG 2.2 AA (contrasto, focus visibile, navigazione da tastiera, zoom 200 %, "riduci movimento").
- Schemi e diagrammi realizzati in HTML/CSS, senza immagini, leggibili in entrambi i temi.
- Font locali, nessuna risorsa da CDN esterne; Content Security Policy restrittiva.

### Gestione dei contenuti e "publish guard"
- Tutti i testi vivono in file di contenuto separati dal markup, ciascuno con stato `draft` / `approved`.
- La build di produzione si interrompe automaticamente se trova bozze, valori temporanei o domande aperte.
- Una build distinta, etichettata e verificabile, è riservata ai test chiusi; il passaggio al sito pubblico
  controlla etichette e identità dell'immagine in esecuzione.

### Modulo richieste (backend)
- API REST versionata con validazione rigorosa dei dati in ingresso.
- Protezione anti-spam: token del modulo, campo trappola, limiti di frequenza su più livelli.
- Coda di notifiche e servizio di invio separato dall'API.
- Conservazione dei dati con scadenze configurabili e strumenti a riga di comando per statistiche ed esportazione.
- Migrazioni del database versionate.

### Operatività di produzione
- Reverse proxy con HTTPS, intestazioni di sicurezza e limiti di frequenza; log di accesso senza indirizzi IP.
- Backup giornalieri cifrati con rotazione e verifica periodica automatica del ripristino.
- Monitoraggio periodico (disponibilità esterna, stato dei servizi, scadenza dei certificati, spazio disco).
- Rinnovo automatico dei certificati TLS.
- Accesso amministrativo tramite VPN; strumento di manutenzione con comandi in whitelist e account di servizio
  a privilegi ridotti.
- Pacchetto di distribuzione autonomo per l'amministratore di sistema: istruzioni, checklist di collaudo,
  checksum e build riproducibile (immagini base fissate per digest, dipendenze transitive bloccate).

---

## Architettura

```mermaid
flowchart LR
    U[Browser utente] -->|HTTPS| N

    subgraph Server["Server di produzione (Docker Compose)"]
        direction LR
        subgraph EDGE["Rete edge"]
            N[Nginx<br/>TLS, CSP, rate limit]
        end
        subgraph APP["Rete applicativa"]
            F[Frontend<br/>Next.js]
            B[Backend API<br/>FastAPI]
            W[Notifier<br/>invio notifiche]
        end
        subgraph DATA["Rete dati interna (non esposta)"]
            P[(PostgreSQL)]
            R[(Redis)]
        end
        N --> F
        N -->|/api/v1| B
        F -->|solo via API| B
        B --> P
        B --> R
        W --> P
    end

    W -->|SMTP| M[Servizio di posta]

    subgraph OPS["Operatività (systemd)"]
        BK[Backup cifrati<br/>+ verifica ripristino]
        MON[Monitoraggio]
        CERT[Rinnovo certificati]
    end
    BK -.-> P
    MON -.-> N
    CERT -.-> N

    ADM[Amministratore] -->|VPN| Server
```

**Principi architetturali**
1. Il frontend non accede mai direttamente al database: tutti i dati passano dall'API.
2. PostgreSQL e Redis sono raggiungibili solo dalla rete interna, senza porte pubbliche.
3. Segreti esclusivamente in file d'ambiente e file di segreti fuori dal controllo versione.
4. Tutti i container girano senza privilegi di root.
5. Tre zone separate: sito pubblico, infrastruttura interna dell'azienda, ambiente del cliente.
   I modelli linguistici locali non vengono mai ospitati sul server pubblico.

---

## Stack Tecnologico

| Area | Tecnologie |
|---|---|
| Frontend | TypeScript (strict), Next.js 16 (App Router), React 19, Tailwind CSS 4, Motion |
| Backend | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 (async) + asyncpg, Alembic, Uvicorn |
| Dati | PostgreSQL 17 + pgvector, Redis 8 |
| Infrastruttura | Docker, Docker Compose, Nginx (unprivileged), systemd timers, WireGuard, Let's Encrypt / Certbot |
| Sicurezza e operatività | GnuPG (backup cifrati), Content Security Policy, rate limiting, sudoers con whitelist |
| Qualità | pytest, Ruff, ESLint, controllo tipi TypeScript, smoke test, audit delle dipendenze (OSV, npm audit) |

---

## Il mio Ruolo e Contributo

Ho guidato il progetto dalla definizione dei requisiti fino al pacchetto di distribuzione per la produzione:

- **Architettura:** modello a zone isolate, separazione delle reti Docker, registro delle decisioni architetturali.
- **Requisiti e documentazione:** specifica tecnica del sito, piano di consegna con priorità P0/P1/P2,
  documentazione di sicurezza, deployment e runbook di lancio.
- **API:** modulo richieste in FastAPI con validazione, anti-spam, rate limiting, coda di notifiche,
  migrazioni e test automatici.
- **Frontend:** design system con temi chiaro/scuro e accessibilità WCAG AA, pagine del sito,
  sistema di contenuti con approvazione e blocco automatico delle bozze in produzione.
- **Production compose:** configurazione di produzione con container non privilegiati, reti separate,
  immagini fissate per digest e build riproducibili.
- **Deploy, backup e monitoraggio:** backup cifrati con verifica del ripristino, monitoraggio, rinnovo dei
  certificati, accesso amministrativo via VPN, strumenti di manutenzione a privilegi minimi e checklist di collaudo.

Lo sviluppo è stato realizzato con un flusso di lavoro assistito dall'IA (Claude Code) sotto la mia direzione:
definizione dei requisiti, decisioni architetturali e di sicurezza, revisione e accettazione di ogni fase.

---

## Nota sulla Privacy

Il codice sorgente si trova in un **repository privato** e non è incluso in questa vetrina.
Questo repository contiene esclusivamente una descrizione di alto livello del progetto: nessun codice,
configurazione, credenziale, dato di clienti o informazione di infrastruttura reale.

L'architettura nel dettaglio e frammenti di codice significativi possono essere mostrati **su richiesta durante
un colloquio**.
