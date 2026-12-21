# LYAM ON TRAIL

Sito personale dedicato a cammini, trekking, escursioni, corsa e attrezzatura.

## Struttura
- `index.html`: homepage
- `cammini.html` e le pagine dedicate: guide ai percorsi
- `diario.html` e `diario-gas.html`: racconti delle esperienze realmente vissute
- `escursioni.html`: archivio dinamico alimentato da `escursioni-data.json`
- `corsa.html`: sezione corsa
- `attrezzatura.html`: equipaggiamento utilizzato
- `chi-sono.html`: presentazione del progetto

## Aggiornamento escursioni
La pagina `escursioni.html` legge `escursioni-data.json`. Per aggiungere una scheda è sufficiente aggiungere un oggetto all'array `activities`, mantenendo un identificativo univoco. I campi facoltativi per i collegamenti vanno compilati solo con URL verificati.

## Pubblicazione
Il sito è ospitato su GitHub Pages nel repository `WalkingLyam/LyamOnTrails`.

Le fotografie personali e la versione inglese saranno aggiunte in una fase successiva.
