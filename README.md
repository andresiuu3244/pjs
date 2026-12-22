# PDF Tools

Webapp gratuita e installabile come PWA, pubblicabile con GitHub Pages. Interfaccia in italiano, responsive e con tema chiaro/scuro.

## Funzioni
- Unisci PDF
- Immagini JPG/PNG/WEBP in PDF
- Estrai intervalli di pagine
- Ruota pagine
- Elimina pagine
- Riordina pagine
- Aggiungi filigrana
- Comprimi PDF tramite ricostruzione raster

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub (ad esempio `pdf-tools`).
2. Carica tutti i file di questa cartella nella root del repository.
3. Vai in **Settings → Pages**.
4. In **Build and deployment**, seleziona **Deploy from a branch**, branch `main`, cartella `/ (root)` e salva.
5. Attendi la pubblicazione e apri l'indirizzo GitHub Pages.

Per installarla su iPhone: apri il sito in Safari → Condividi → Aggiungi alla schermata Home.

## Privacy e limiti
I file vengono elaborati localmente nel browser. Le librerie PDF sono caricate da CDN, quindi al primo avvio è necessaria una connessione Internet. Non viene configurato alcun caricamento dei documenti su un server.

La compressione converte ogni pagina in immagine: il testo non sarà più selezionabile o ricercabile, i link e i moduli possono andare persi e il risultato può anche essere più grande dell'originale. Verifica sempre il risultato. Non è adatta a documenti che richiedono accessibilità o testo copiabile.

La funzione immagini in PDF supporta JPEG, PNG e WEBP (WEBP viene convertito in JPEG). PDF protetti da password o con strutture non standard potrebbero non essere modificabili.
