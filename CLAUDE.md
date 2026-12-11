# Clean Air Litigation Database — istruzioni per Claude

Sito statico del database del contenzioso sulla qualità dell'aria del progetto R2CA “The Right to Clean Air” dell'Università di Torino (https://hubtolaw.it/projects/r2ca-the-right-to-clean-air/). Il sito è in inglese; i contenuti sono della redazione del progetto, che scrive gli abstract in italiano e li pubblica in traduzione inglese. Il sito è pubblicato nella versione definitiva (dicembre 2026).

## Struttura del repository

- `site/` — la pagina e i suoi file:
  - `index.html`: testi della pagina (presentazione, About, Methodology, piè di pagina) e struttura dell'interfaccia;
  - `assets/style.css`, `assets/app.js`: stile e logica (mappa con d3 7.9.0 e topojson 3.0.2 da cdnjs, filtri, elenco, scheda di dettaglio, bandiere circle-flags da jsDelivr);
  - `data/countries-110m.json` (mappa world-atlas 110m) e `data/iso-a2.json` (codici ISO numerici → alpha-2, per le bandiere);
  - `admin/`: pannello redazionale Decap CMS (`index.html` + `config.yml`).
- `site/data/latest-additions.json` — voci del riquadro “Latest additions” della homepage (`items`: `slug`, `added` AAAA-MM-GG, `headline`), modificabili dal pannello in “Homepage”; la build verifica che ogni `slug` esista.
- `cases/` — un file JSON per caso. È l'unica cartella che i redattori modificano, dal pannello `/admin`.
- `scripts/build.py` — valida ogni caso, li unisce in `data/cases.json` e copia `site/` in `_site/`. Se un caso non è valido la build si ferma e online resta l'ultima versione pubblicata.
- `.github/workflows/deploy.yml` — a ogni push su `main` esegue la build e pubblica `_site/` su GitHub Pages; si può avviare anche a mano (`workflow_dispatch`).
- `docs/` — guida per i redattori (in italiano) e tabella dei codici paese.
- `_site/` è generata: non si modifica e non si committa (è in `.gitignore`).

Anteprima locale:

```bash
python3 scripts/build.py
python3 -m http.server 8766 -d _site
```

## Formato di un caso (`cases/<slug>.json`)

```json
{
 "slug": "commission-v-romania-c-638-18-pm10",
 "name": "Commission v Romania (C-638/18) (PM10)",
 "year": 2020,
 "date": "30 April 2020",
 "status": "Decided",
 "geography": { "country": "Romania", "iso_n3": "642" },
 "jurisdiction": { "type": "CJEU", "court": "Court of Justice of the European Union (CJEU) – Seventh Chamber" },
 "docket": "C-638/18",
 "description": "…",
 "outcome": "…",
 "topics": [],
 "sources": [ { "label": "eur-lex.europa.eu", "url": "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0638" } ]
}
```

Regole dei campi:

- `slug`: minuscolo, cifre e trattini; coincide con il nome del file. Non si cambia dopo la pubblicazione, perché è nell'indirizzo della scheda.
- `year`: anno della prima data riportata nella scheda. L'elenco è ordinato dalla data più recente trovata nel campo `date` (la build la calcola nel campo derivato `latest`).
- `date`: date come vanno mostrate, nella forma “31 May 2021”; più date separate da punto e virgola.
- `status`: solo uno di questi valori: `Decided`, `Decided — appeal pending`, `Decided — merits pending`, `Decided — enforcement ongoing`, `Pending`, `Inadmissible`. Il filtro per stato del sito si basa sulle parole “pending” ed “enforcement”.
- `geography`: paese dei fatti. Per i ricorsi contro più Stati davanti a corti od organi internazionali, il primo Stato convenuto (regola dichiarata nella pagina Methodology). `iso_n3` è il codice ISO 3166-1 numerico a tre cifre che aggancia il caso alla mappa (tabella in `docs/codici-paesi.md`).
- `jurisdiction.type`: `Domestic`, `CJEU`, `ECtHR` oppure `UN`; `court` è testo libero.
- `docket`: facoltativo; numero di causa o di ricorso.
- `description` (di che cosa tratta il caso) e `outcome` (che cosa è stato deciso e stato del procedimento): obbligatori.
- `topics`: facoltativo, oggi vuoto.
- `sources`: elenco di `{label, url}`; `url` può mancare se la fonte non è online.
- `related`: facoltativo; elenco di `slug` di schede collegate (per esempio la pronuncia della Corte di giustizia e il giudizio nazionale). Il sito mostra il riquadro “Related entries” su entrambe le schede; la build verifica che gli slug esistano.

Se si cambia lo schema, vanno allineati insieme `scripts/build.py` (validazione), `site/assets/app.js` (resa) e `site/admin/config.yml` (campi del modulo).

## Regole sui contenuti

- I testi sono della redazione. Si traducono fedelmente dall'italiano, senza aggiunte, omissioni o correzioni nel merito. Una correzione di fatto si fa solo se la redazione la chiede, dopo averla verificata su una fonte primaria, e aggiungendo quella fonte tra le `sources`.
- Inglese britannico e registro accademico neutro. Virgolette curve “ ” (quelle interne ‘ ’). Forme societarie italiane in minuscolo con i punti (s.p.a., s.r.l.); quelle estere restano invariate.
- Corti e uffici giudiziari non inglesi (italiani compresi) si indicano con il nome originale, seguito alla prima occorrenza in ogni scheda dalla traduzione inglese tra parentesi: “Corte d’Assise di Taranto (Taranto Assize Court)”, “Tribunale di Milano (Milan District Court)”, “Corte di Cassazione, Sezioni Unite civili (Italian Supreme Court of Cassation, Joint Civil Divisions)”, “Corte costituzionale (Italian Constitutional Court)”, “GIP (giudice per le indagini preliminari, preliminary investigations judge)”, “Conseil d’État (French Council of State)”. Leggi e codici restano in inglese (Code of Civil Procedure, Decree-Law no. …).
- I nomi con cui sono noti i casi e gli atti (“Ambiente Svenduto”, “Terra dei Fuochi”, “decreto salva-Ilva”, “Affaire du siècle”) restano solo in lingua originale, tra virgolette, senza traduzione.
- Nei nomi dei casi si usa “v” senza punto; i nomi delle parti restano in lingua originale; per i casi della Corte di giustizia UE e della Corte EDU si usa la forma inglese consolidata.
- Gli indirizzi web si riportano esattamente come sono, senza reindirizzamenti (per esempio di Google).

## Pannello redazionale (`site/admin/config.yml`)

Il backend è `git-gateway` con l'autenticazione PKCE di DecapBridge. Quattro righe dipendono dall'account: `repo` (proprietario/nome del repository), `auth_endpoint` e `auth_token_endpoint` (contengono l'identificativo del sito su DecapBridge) e `site_url`. Il file è sensibile all'indentazione: dopo ogni modifica va controllato che sia YAML valido.

## Pubblicazione e controlli

- Dopo ogni push, si segue l'esecuzione con `gh run watch` e si controlla il sito online (per esempio con `curl` su `data/cases.json`). GitHub Pages tiene le pagine in cache fino a circa 10 minuti.
- Dal lancio (dicembre 2026) `site/index.html` non ha più il `noindex` e i motori di ricerca possono indicizzare il sito; il pannello `/admin` resta escluso (`noindex` in `site/admin/index.html`). Non vanno reintrodotte diciture di “anteprima”.
- Per un dominio personalizzato: Settings → Pages → Custom domain e record CNAME presso chi gestisce il dominio; poi si aggiornano `site_url` in `config.yml` e il “CMS URL” del sito su DecapBridge.

## Sicurezza

- Non chiedere né scrivere token o password. Il token GitHub che usa DecapBridge si inserisce solo nel pannello di DecapBridge.
- Il repository è pubblico: non vanno committate note interne, valutazioni di lavoro o dati personali non destinati alla pubblicazione.
