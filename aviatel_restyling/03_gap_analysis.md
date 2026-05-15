# 03 — Gap analysis

## A. Contenuti mancanti (da creare)

### A1. Case study strutturati per settore

Il sito ha una sola case history, anonima e datata. Servono almeno
quattro casi reali, strutturati con stesso template, raggruppati per
settore target del piano commerciale.

Template proposto per ogni case study:

- Cliente (o settore + dimensioni se non c'è autorizzazione al naming)
- Sede e anno dell'intervento
- Situazione di partenza in 3 righe (problema operativo, non tecnico)
- Intervento Aviatel (cosa è stato fatto, durata cantiere)
- Risultato misurabile (riduzione fermi, ore recuperate, costo evitato,
  copertura wifi, ecc.)
- Eventuale citazione del referente cliente
- Foto reale (sopralluogo, installazione finita, sala server)

Casi prioritari da produrre, uno per settore:

1. **PMI manifatturiera nord Italia** — rifacimento cablaggio + wifi
   industriale di stabilimento.
2. **Ente pubblico** — migrazione centralino verso VoIP/UCC.
3. **Studio professionale** — videosorveglianza + controllo accessi
   multi-sede.
4. **Azienda multi-sede / retail** — rete unificata e telefonia su sedi
   distaccate.

### A2. Pagina prodotto/servizio principale dedicata

Manca una pagina che faccia da hub commerciale alla principale offerta.
Dal segnale "flyer Kalliope caricato a febbraio 2025" risulta che la
piattaforma UCC Kalliope è offerta core, ma sul sito non emerge come
prodotto distinto: è citato solo come tecnologia generica.

Servono pagine "prodotto" con:

- Cosa fa il prodotto in 3 bullet di beneficio
- Per chi è (taglia azienda, settore tipico)
- Cosa include (hardware, software, formazione, manutenzione)
- Tempi tipici di attivazione
- Domande frequenti
- CTA primaria (demo o check-up)

### A3. Risorsa scaricabile

Non esiste materiale prodotto da Aviatel. Il PDF Kalliope è materiale
del fornitore, non di Aviatel. Serve almeno un documento prodotto in
casa, dal valore concreto per il decisore.

Tre possibili candidati (in ordine di valore per il target del brief):

1. **"Check-list per scegliere il centralino telefonico aziendale nel 2026"**
   — utile a IT manager e titolari PMI che si interrogano sul passaggio
   a VoIP/UCC. Catturabile via form email.
2. **"Come si certifica un cablaggio strutturato: cosa pretendere
   dall'installatore"** — utile a facility manager. Molto tecnico,
   posiziona Aviatel come autorità.
3. **"Le 7 cose da controllare prima di un audit di videosorveglianza
   per la PA"** — utile per il segmento enti pubblici.

Per ogni risorsa: landing dedicata con form di 4 campi, sequenza email
di follow-up automatica (2-3 mail).

### A4. Pagina "Settori serviti" o pagine settoriali

Il sito non distingue mai i settori che servirà. Per il target del
brief (PMI manifatturiere, studi professionali, PA del nord Italia)
servono pagine verticali:

- "Servizi per la PMI manifatturiera"
- "Servizi per studi professionali"
- "Servizi per la Pubblica Amministrazione"

Ogni pagina settoriale ripete la stessa struttura: problemi tipici del
settore → cosa Aviatel risolve → 1-2 case study → CTA. È il modo più
veloce di intercettare ricerche commerciali specifiche.

### A5. Pagina "Numeri" / certificazioni

Tutti i numeri citati nel brief (27 anni, 330+ installazioni/anno,
23 PA gestite, ISO 9001 + 14001) sono assenti dal sito. Vanno
distribuiti in homepage e raccolti in una sezione "Aviatel in
numeri / Certificazioni" nella pagina "Chi siamo" rinnovata.

### A6. Pagina team

Per un'azienda di 10 persone con 27 anni di anzianità, l'assenza del
team sul sito è una scelta sbagliata. Servono almeno:

- Foto e nomi dei 3-5 ruoli chiave (CEO, responsabile tecnico,
  responsabile vendite, responsabile assistenza).
- Eventuale foto di gruppo davanti alla sede.

### A7. Sezione "lavora con noi"

Per un'azienda tecnica che cerca tecnici sul territorio (mercato
saturato), una pagina carriere migliora reclutamento e segnale di
solidità. Bassa priorità rispetto al resto, ma da prevedere.

---

## B. Pagine ridondanti o da accorpare

| Coppia/gruppo | Decisione | Note |
|---|---|---|
| `/comunicazione/` + `/sistemi-comunicazione/` | Consolidare in una unica pagina servizio. 301 da `/comunicazione/`. | URL finale: nuovo slug parlante (vedi `04_piano_restyling.md`). |
| `/cablaggio-networking-e-wifi/` + `/cablaggi-strutturati-networking-e-wifi/` | Consolidare in una unica pagina. 301 dal duplicato. | Mantenere quella indicizzata meglio (probabilmente `/cablaggio-…`). |
| `/clienti/` + `/case-history/` | Mantenere distinte ma collegate. Loghi su una, casi narrativi sull'altra. Loghi cliccabili dove esiste un caso associato. | |
| `/chi-e-aviatel/` + `/il-metodo-aviatel/` | Mantenere distinte, ma riposizionare nella sitemap: "Metodo" diventa pagina di vendita, "Chi è" diventa pagina di credibilità. | |
| `/impianti-tecnologici/` (hub) | Da eliminare come pagina propria, sostituire con menu di navigazione strutturato. La pagina cappello che elenca tutto è obsoleta. | |
| `/informazioni/` | Trasformare in pagina legale unica `/privacy-cookie/` + dati societari nel footer. | |

---

## C. Pagine/URL da eliminare o reindirizzare

| URL | Azione | Destinazione |
|---|---|---|
| `/impianti_elettrici.aspx` | 301 | `/impianti-elettrici-illuminotecnica/` (o nuovo slug) |
| `/comunicazione/` | 301 | nuova pagina comunicazione consolidata |
| `/cablaggi-strutturati-networking-e-wifi/` | 301 | nuova pagina rete consolidata |
| `/impianti-tecnologici/` | 301 | homepage o pagina indice servizi |
| Tutti i PDF di terzi caricati nei media WordPress | Mantenere ma non linkarli pubblicamente fuori contesto | n/d |

---

## D. Lacune narrative tra prima visita e contatto

Oggi il visitatore "ideale" del sito (IT manager di una PMI
manifatturiera con un'esigenza specifica) attraversa questo percorso:

1. Atterra sulla homepage. Legge "system integrator di fiducia". Capisce
   poco e cerca le pagine servizio.
2. Apre la pagina servizio. Trova una descrizione tecnica della
   categoria. Non trova la sua casistica, non trova un cliente come lui.
3. Cerca "case history". Trova un caso anonimo del 2018, con ISDN.
   Si dubita dell'aggiornamento dell'azienda.
4. Va su Clienti. Vede una decina di loghi, non capisce a cosa siano
   collegati.
5. Esce. Apre un'altra scheda con un competitor.

Il sito non porta da nessuna parte: non c'è una sequenza che intercetta
un dubbio, lo affronta con una prova, e propone un'azione chiara.

Le tre lacune più gravi nel funnel:

**Lacuna 1 — Dall'hero al pain.** L'hero non nomina il problema del
cliente. Va aggiunta una fascia "Cosa risolviamo" subito sotto l'hero
con i tre problemi più frequenti del target.

**Lacuna 2 — Dalla pagina servizio alla prova.** Le pagine servizio non
linkano a un caso reale. Vanno collegate a uno o due case study per
ogni servizio.

**Lacuna 3 — Dalla pagina servizio all'azione.** Le pagine servizio non
hanno CTA primaria. Vanno chiuse tutte con un'unica azione: "Prenota un
check-up tecnologico gratuito".

---

## E. Sintesi delle priorità

| Priorità | Item | Tempo stimato |
|---|---|---|
| Must | Riscrivere homepage con hero, numeri, CTA primaria | 1 settimana |
| Must | Produrre 4 case study strutturati per i 4 settori target | 3-4 settimane |
| Must | Riscrivere le 4 pagine servizio principali con tono "problema → soluzione" | 2 settimane |
| Must | Unica CTA primaria coerente su tutto il sito ("check-up tecnologico gratuito") | 1 settimana |
| Must | 301 redirect e cleanup URL duplicate | 2 giorni |
| Must | Form di contatto qualificante + email `info@` | 3 giorni |
| Should | Aggiunta sezione team con foto e ruoli | 2 settimane (incluso shoot) |
| Should | Una risorsa scaricabile (check-list centralino) | 2 settimane |
| Should | Pagine settoriali (manifatturiero, PA, studi professionali) | 3 settimane |
| Nice | Pagina "lavora con noi" | 1 settimana |
| Nice | Calendly integrato per call di 30 min | 2 giorni |
| Nice | Blog/news per SEO long-tail | continuo, post-lancio |
