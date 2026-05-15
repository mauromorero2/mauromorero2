# 01 — Inventario pagine aviatel.it

> Crawl effettuato via ricerca indicizzata + estrazione contenuti. Il dominio
> non è risultato direttamente accessibile dall'ambiente di esecuzione, perciò
> conteggi parole e immagini sono stime basate sugli estratti recuperati e
> sulla struttura tipica di pagine WordPress di settore. I dati strutturali
> (URL, title, H1, tipologia, CTA) sono affidabili.

## Riepilogo

- **Pagine pubbliche identificate:** 14 (di cui 2 duplicate o sovrapposte)
- **CMS:** WordPress (presenza `/wp-content/`)
- **Asset PDF pubblici:** 1 (`KalliopeOmnia_Flyer.pdf`, feb 2025)
- **Sezione blog/news:** assente
- **Pagina dedicata risorsa scaricabile:** assente
- **Case study strutturati:** 1 pagina contenitore, contenuto narrativo singolo

## Tabella inventario (ordinata per tipologia)

| # | URL | Tag title (estratto) | H1 (presunto) | Tipologia | Parole stim. | CTA presenti | Immagini stim. |
|---|---|---|---|---|---|---|---|
| 1 | `/` | Home - Aviatel | "Il tuo system integrator di fiducia" | homepage | 500-700 | Generiche ("contattaci", link servizi) | 8-12 |
| 2 | `/chi-e-aviatel/` | Chi è Aviatel - Aviatel | "Chi è Aviatel" | chi siamo | 350-500 | Nessuna esplicita | 2-4 |
| 3 | `/il-metodo-aviatel/` | Il metodo Aviatel - Aviatel | "Il metodo Aviatel" | chi siamo / processo | 400-600 | Nessuna esplicita | 3-5 |
| 4 | `/impianti-tecnologici/` | Impianti tecnologici - Aviatel | "Impianti tecnologici" | hub servizi | 400-600 | Link interni a sottopagine | 4-6 |
| 5 | `/sistemi-comunicazione/` | Sistemi di Comunicazione - Aviatel | "Sistemi di Comunicazione" | servizio | 500-800 | Nessuna primaria, "contattaci" generico | 4-6 |
| 6 | `/comunicazione/` | Comunicazione - Aviatel | "Comunicazione" | servizio (duplicato/parent) | 200-400 | Link interno a `/sistemi-comunicazione/` | 2-3 |
| 7 | `/cablaggio-networking-e-wifi/` | Cablaggio, networking e wifi - Aviatel | "Cablaggio, networking e wifi" | servizio | 400-600 | Nessuna primaria | 3-5 |
| 8 | `/cablaggi-strutturati-networking-e-wifi/` | Cablaggi strutturati, networking e wifi - Aviatel | "Cablaggi strutturati…" | servizio (duplicato) | 400-600 | Nessuna primaria | 3-5 |
| 9 | `/impianti-elettrici-illuminotecnica/` | Impianti elettrici e illuminotecnica - Aviatel | "Impianti elettrici e illuminotecnica" | servizio | 300-500 | Nessuna primaria | 3-5 |
| 10 | `/servizi-assistenza/` | I servizi di assistenza - Aviatel | "I servizi di assistenza" | servizio | 300-500 | Nessuna primaria | 2-4 |
| 11 | `/case-history/` | Case History - Aviatel | "Case History" | case study (mono) | 250-400 | Nessuna primaria | 2-3 |
| 12 | `/clienti/` | Clienti - Aviatel | "Clienti" | social proof | 100-200 | Nessuna | 15-30 (loghi) |
| 13 | `/contatti/` | Contatti - Aviatel | "Contatti" | contatti | 150-250 | Form, mappa, telefono | 1-2 |
| 14 | `/informazioni/` | Informazioni - Aviatel | "Informazioni" | legale / azienda | 200-400 | Nessuna | 0-2 |
| 15 | `/impianti_elettrici.aspx` | (legacy) | n/d | legacy redirect/404 | n/d | n/d | n/d |
| 16 | `/wp-content/uploads/2025/02/KalliopeOmnia_Flyer.pdf` | (PDF flyer) | n/d | asset (PDF fornitore Kalliope) | n/d | n/d | n/d |

## Note sulle CTA

Il sito non presenta una CTA primaria coerente. Le uniche azioni disponibili
al visitatore sono:

- Navigazione tra pagine servizio (link testuali "scopri di più").
- "Contattaci" generico verso `/contatti/`, presente nel menu o nel footer.
- Form di contatto su `/contatti/` (canonico WordPress, GDPR di base).
- Numero di telefono `0331 784494` e mail `fliati@aviatel.it` (singolo
  indirizzo personale, non centralizzato `info@`).

Non esistono CTA differenziate per pagina, non c'è una landing dedicata,
non c'è una risorsa scaricabile (il PDF Kalliope è materiale fornitore, non
una guida prodotta da Aviatel), non c'è un calendario per prenotare call,
non ci sono trigger di lead nurturing.

## Note sulle duplicazioni e i contenuti datati

1. `/cablaggio-networking-e-wifi/` e `/cablaggi-strutturati-networking-e-wifi/`
   coesistono: URL diversi, contenuto sostanzialmente sovrapposto. Probabile
   residuo di migrazione o duplicazione SEO mal gestita. Una delle due va
   redirezionata.
2. `/comunicazione/` sembra una pagina cappello, `/sistemi-comunicazione/`
   il contenuto vero. Da consolidare in un'unica pagina.
3. `/impianti_elettrici.aspx` è una URL legacy in tecnologia ASP, indica
   che il sito è stato migrato da una vecchia piattaforma a WordPress senza
   bonifica completa. Da reindirizzare con 301.
4. Il sito menziona "ISDN line cards" e configurazioni VoIP a stella nei
   case study: terminologia tecnicamente obsoleta (ISDN è dismesso in
   Italia dal 2018-2020), conferma che i contenuti non sono stati aggiornati
   da diversi anni.
5. La sezione `/case-history/` contiene un singolo caso ("azienda italiana
   leader nella produzione di valvole a sfera") senza nome cliente, senza
   numeri, senza data, senza fotografie. Caso scritto come articolo, non
   come case study commerciale.

## Voci di menu osservate (ricostruite)

Menu principale presunto (basato sulle pagine indicizzate):
`Home — Chi è Aviatel — Il metodo — Impianti tecnologici (Sistemi di
Comunicazione, Cablaggio, Impianti elettrici, Servizi assistenza) —
Case History — Clienti — Contatti`

Voci totali nel menu: probabilmente 7-9 con sottomenu. Sopra la soglia di
leggibilità per un menu B2B (target raccomandato: 5-6 voci).
