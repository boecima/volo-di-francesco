# Il volo di Francesco

Un piccolo gioco dentro un presepe francescano ricostruito in 3D (gaussian splat).

- Trascina per girare intorno al presepe, rotella per avvicinarti.
- San Francesco, disegnato a linee di corda, vola a otto e segue il tuo sguardo.
- Doppio clic: Francesco vola veloce in quel punto.
- Benedici le sei rondini; ogni tanto passano un asinello, il bue e qualche pecora.
- Se Francesco tocca l'asinello, l'asinello diventa un unicorno con le ali.

## Come si apre

Il gioco è una pagina statica: `index.html`, la scansione `presepe.spz` e la cartella `vendor/`
(three.js e Spark, il motore che disegna lo splat). Va servito da un server web, ad esempio GitHub Pages
oppure in locale con `python3 -m http.server` nella cartella; aperto come file dal disco non carica la scansione.

## Solo il presepe, versione leggera

Nella cartella `presepe/` c'è una pagina con il solo presepe 3D, senza gioco, pensata per il telefono:
scansione alleggerita (circa un terzo dei punti, 9 MB invece di 30), un dito per girare, due per avvicinarsi,
e un volo automatico. Con GitHub Pages si apre aggiungendo `presepe/` all'indirizzo del sito.
