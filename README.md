# Guardianìa antincendio

Sito del toolkit per la guardianìa antincendio volontaria nelle riserve
naturali siciliane. Prototipo realizzato per la tesi di laurea magistrale
in Advanced Design dei Servizi di Fabio Cusumano, Università di Bologna.

Il sito è statico: quattordici pagine HTML autoconsistenti più la cartella
`assets` con fotografie, loghi e il video di apertura. Non ci sono
dipendenze e non serve una compilazione.

## Stato

In revisione. Le pagine contengono `<meta name="robots" content="noindex,
nofollow">`, ed è quella riga a tenere il sito fuori dai motori di ricerca.
Il `robots.txt` incluso qui vale solo se il sito sta nella radice del
dominio: servito da una sottocartella non viene letto dai crawler, perché
lo cercano sempre in `https://guardiania-antincendio.github.io/robots.txt`.
Per coprire anche quello basta un secondo repository chiamato
`guardiania-antincendio.github.io` con dentro il solo `robots.txt`.

Il sito circola per link e non è protetto da password. Quando diventa
pubblico va tolta la riga `noindex` dalle quattordici pagine, e con essa
il `robots.txt`.

## Pubblicazione

GitHub Pages, ramo `main`, cartella radice.
Indirizzo: https://guardiania-antincendio.github.io/toolkit/

Tutti i collegamenti fra le pagine e verso `assets` sono relativi, quindi il
sito funziona anche servito da una sottocartella come questa.

## Cosa manca

Sei riquadri immagine sono ancora segnaposto, e sono vuoti anche nel
prototipo Figma: le tre schede in cima a "Metodi di prenotazione" e le tre
figure di "Gestione generale del gruppo". I nomi dei file che il sito cerca
sono elencati in `assets/NOMI-FILE.txt`.

I recapiti nel piede, cioè mail, Telegram, WhatsApp, Instagram e Facebook,
e la licenza sono ancora da decidere.
