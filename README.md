# Sito web – Dott. Michele Quartieri

Sito one-page per uno studio di commercialista e revisore legale. Solo front-end: un unico file HTML con CSS e JavaScript inclusi, senza build né dipendenze da installare.
https://ccarlons.github.io/Sito-Dott.-Quartieri-Michele/

## Struttura

```
studio-mq.html   → intero sito (pagina principale + informative legali)
README.md        → questo file
```

Rinomina `studio-mq.html` in `index.html` quando lo carichi sull'hosting.

## Sezioni

**Pagina principale**
- **Navbar fissa:** logo MQ, link a Servizi, Lo studio e Contatti, pulsante "Prenota una consulenza gratuita" e interruttore modalità notte. Sotto i 860 px diventa menu a hamburger.
- **Hero:** gradiente blu con nome del professionista e titolo.
- **Servizi:** 9 card.
- **Lo studio:** testo di presentazione e tre principi di lavoro.
- **Contatti:** sede, telefono, email, orari, pulsante "Chiama ora" e link a Google Maps.
- **Footer:** dati fiscali, navigazione, contatti e informative.

**Informative legali** (stessa pagina, vista separata)
- `#privacy` → Privacy Policy
- `#cookie` → Cookie Policy

Il cambio di vista usa l'hash dell'URL, quindi non servono server né router. I link legali condivisibili sono `…/index.html#privacy` e `…/index.html#cookie`.

## Modalità notte

- Colori definiti come variabili CSS in `:root` (chiare) e nei due blocchi `prefers-color-scheme: dark` / `[data-theme="dark"]` (scure).
- Al primo accesso segue le impostazioni del dispositivo; la scelta manuale viene salvata in `localStorage` con chiave `theme`.
- Il passaggio avviene con una transizione di 0,6 s. Per modificarla, cambia i valori `.6s` nelle regole `transition`.
- Per cambiare i colori della modalità notte, modifica le variabili nei due blocchi scuri, compresa `--ft` (sfondo del footer).

## Da personalizzare

| Cosa | Dove |
|---|---|
| Testo "Lo studio" e i tre principi | sezione `#studio` |
| Testi delle card | sezione `#servizi` |
| Indirizzo, telefono, email, orari | sezione `#contatti`, footer, Privacy Policy |
| Link Google Maps | pulsante "Apri su Google Maps" in `#contatti` |
| Colori | variabili all'inizio del `<style>` |
| Titolo scheda browser | tag `<title>` |

## Note legali e privacy

- Il sito non ha form né analytics e usa solo `localStorage` tecnico per la modalità notte. Per questo non c'è un banner cookie.
- **Se aggiungi** Google Analytics, mappe incorporate, video YouTube, pixel pubblicitari o un form con invio dati, serve un banner con consenso preventivo (ad es. iubenda o Cookiebot) e vanno aggiornate Privacy e Cookie Policy.
- I testi legali sono una base generica: fai verificare da un consulente prima della pubblicazione.
- I caratteri (Libre Baskerville e Inter) sono caricati da Google Fonts. Il caricamento dai server Google trasmette l'IP del visitatore. Per evitarlo, scarica i font e inseriscili in locale con `@font-face`.

## Pubblicazione

Qualsiasi hosting statico va bene (Netlify, Cloudflare Pages, GitHub Pages o uno spazio web tradizionale): basta caricare `index.html`.

## Possibili sviluppi

- Form di contatto con un servizio esterno o un piccolo backend.
- Mappa incorporata, solo dopo un banner con consenso.
- Pagine legali in file separati, se l'hosting o il CMS lo richiedono.
