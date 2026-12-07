# Step 1 - Preview / Reduce

Crea una preview ottimizzata e leggera dalla scansione high-poly.

Il tempo di elaborazione dipende dalla densità della scansione e dalla potenza del computer: una scansione con milioni di poligoni può richiedere anche circa un minuto o più su un PC di media potenza.

<div style="width:100%; text-align:left;">
  <img decoding="async" fetchpriority="high" src="../../img/step1-reduce.gif" alt="Controllo Optimize Reduce di ScanReady che aggiorna la densità della preview low-poly" style="max-width:820px;width:100%;">
</div>

<p style="font-size:0.9em; opacity:0.75; margin-top:6px;">
Optimize / Reduce controlla quanta geometria viene mantenuta nella preview low-poly. Il valore predefinito 0.10 crea una preview con circa 90% di poligoni in meno.
</p>

---

## Ottimizzazione adattiva

L'ottimizzazione non viene applicata in modo uniforme su tutto il modello.

ScanReady preserva il dettaglio importante della superficie mentre semplifica in modo più aggressivo le regioni piatte o meno dettagliate.

Questo aiuta a creare asset low-poly più puliti ed efficienti per workflow in tempo reale.

### Adaptive Reduce

Adaptive Reduce è attivo di default e aiuta ScanReady a distribuire la riduzione dei poligoni in modo più intelligente sulla scansione.

Invece di trattare ogni superficie allo stesso modo, permette alle aree piatte di essere ridotte di più e protegge le regioni dove il dettaglio della superficie è più importante.

Questa è la differenza principale tra un semplice passaggio Blender Decimate e il workflow ScanReady. Una decimazione standard può ridurre bordi utili e regioni piatte rumorose con la stessa priorità. ScanReady crea prima pesi adattivi, poi li usa per ridurre le superfici ampie in modo più aggressivo mantenendo più protetti cambi di normale forti, silhouette, bordi e transizioni importanti della forma.

### Visualizzare i pesi adattivi

Lo stesso modello può essere visualizzato con il materiale normale oppure con la modalità **Show Riduzione adattiva**. I colori mostrano dove ScanReady tende a proteggere il dettaglio e dove può ridurre la geometria più aggressivamente.

<div class="sr-uv-compare" data-uv-compare>
  <div class="sr-uv-compare__image">
    <img loading="lazy" decoding="async" src="../../img/adaptive-original.png" alt="Scansione originale con texture" class="sr-uv-compare__base">
    <div class="sr-uv-compare__overlay">
      <img loading="lazy" decoding="async" src="../../img/adaptive-weights.png" alt="Pesi Adaptive Reduce visualizzati con colori" class="sr-uv-compare__top">
    </div>
    <span class="sr-uv-compare__label sr-uv-compare__label--left">Scansione originale</span>
    <span class="sr-uv-compare__label sr-uv-compare__label--right">Riduzione adattiva</span>
    <span class="sr-uv-compare__adaptive-gradient" aria-label="Gradiente dei pesi adattivi: dalla riduzione minima alla riduzione alta"><span class="sr-uv-compare__adaptive-gradient-bar"></span><span class="sr-uv-compare__adaptive-gradient-labels"><span>Riduzione minima</span><span>Riduzione media</span><span>Riduzione alta</span></span></span>
    <button class="sr-uv-compare__handle" type="button" aria-label="Confronta la scansione originale e i pesi Adaptive Reduce" aria-valuemin="0" aria-valuemax="100" aria-valuenow="50"><span></span></button>
  </div>
</div>

<p align="center" style="font-size:0.9em; margin-top:10px;"><strong>Blu:</strong> dettaglio preservato. <strong>Rosso:</strong> maggiore riduzione dei poligoni.</p>

<p align="center"><strong>Sposta il cursore per confrontare la scansione e la distribuzione dei pesi adattivi.</strong></p>

<figure style="max-width: 850px; margin: 1.5em auto;">
  <img loading="lazy" decoding="async" src="../../img/adaptive-weights-wipe.gif" width="1120" height="560" alt="Confronto animato tra la scansione originale dell’Arco di Traiano e la mappa dei pesi adattivi.">
  <figcaption>La tendina rivela i pesi adattivi: il blu protegge i dettagli, il rosso indica una maggiore riduzione.</figcaption>
</figure>

### Confronto della geometria

<div class="sr-uv-compare" data-uv-compare>
  <div class="sr-uv-compare__image">
    <img loading="lazy" decoding="async" src="../../img/step1-decimate-wireframe.png" alt="Wireframe della scansione ridotta con Blender Decimate senza Adaptive Reduce" class="sr-uv-compare__base">
    <div class="sr-uv-compare__overlay">
      <img loading="lazy" decoding="async" src="../../img/step1-adaptive-wireframe.png" alt="Wireframe della scansione ridotta con ScanReady Adaptive Reduce" class="sr-uv-compare__top">
    </div>
    <span class="sr-uv-compare__label" style="left:50%; transform:translateX(-50%); white-space:nowrap;">101.177 facce</span>
    <span class="sr-uv-compare__material sr-uv-compare__material--left" style="top:auto; bottom:12px; left:25%; transform:translateX(-50%); min-width:0; width:46%; white-space:normal;">Blender Decimate</span>
    <span class="sr-uv-compare__material sr-uv-compare__material--right" style="top:auto; bottom:12px; left:75%; transform:translateX(-50%); min-width:0; width:46%; white-space:normal;">ScanReady Adaptive Reduce</span>
    <button class="sr-uv-compare__handle" type="button" aria-label="Confronta Blender Decimate e ScanReady Adaptive Reduce" aria-valuemin="0" aria-valuemax="100" aria-valuenow="50"><span></span></button>
  </div>
</div>

<p align="center"><strong>Sposta il cursore per confrontare la distribuzione della geometria.</strong></p>

A parità di facce, Adaptive Reduce tende a ridurre maggiormente le superfici piatte, conservando più geometria nelle aree con rilievi, bordi e decorazioni. ScanReady usa Blender Decimate, guidandone la riduzione con i pesi adattivi.

Usa il preset Adaptive Reduce come punto di partenza rapido:

- **Balanced** per la maggior parte delle scansioni e degli asset realtime generici.
- **Preserve Details** quando la scansione contiene pieghe importanti, forme scultoree, incisioni o dettagli ravvicinati.
- **Flat Surfaces** quando l'oggetto contiene ampie aree semplici che possono essere semplificate in modo più aggressivo.

Mantieni **Adaptive Method** su **Best Quality** per il lavoro normale. **Legacy** conserva il calcolo Adaptive Reduce originale per compatibilità con progetti precedenti.

<p align="center">
  <img loading="lazy" decoding="async" src="../../img/step1-blender-decimate-vs-scanready.jpg" alt="Confronto tra la scansione high-poly originale e il risultato low-poly ottimizzato da ScanReady" style="max-width:1000px;width:100%;">
</p>

<p align="center">
  <b>Blender Decimate vs ScanReady Adaptive Reduce</b><br>
  <span style="font-size:0.9em; opacity:0.75;">Confronto illustrativo in preparazione: stessa scansione e densità finale simile.</span>
</p>

## Miglioramento performance

Le scansioni pesanti possono diventare rapidamente difficili da gestire dentro Blender.

### Esempio

- Scansione originale: oltre 1 milione di poligoni.
- Possibile target di prova: 20.000 poligoni.

È un esempio, non un risultato garantito: scegli il target in base a silhouette, distanza di osservazione e piattaforma finale.

Questo aiuta a migliorare la risposta del viewport e rende l'asset più facile da elaborare nei workflow in tempo reale.

---

## Preview separata e sorgente high-poly

La riduzione viene applicata a una **preview separata**, mentre la mesh high-poly resta disponibile come sorgente per il bake.

!!! warning "Conserva una copia della scansione originale"
    La preparazione può modificare la sorgente: applicare la scala, unire parti, correggere le normali, rimuovere marcature sharp o frammenti e convertire i materiali, in base alle opzioni attive.

    Salva una copia del file `.blend` prima dello Step 1, soprattutto se devi conservare un originale di archivio.

---

## Perché la riduzione è importante

Le scansioni high-poly sono spesso troppo pesanti per l'uso diretto.

Possono causare:

- performance lente nel viewport;
- scene Blender pesanti;
- esportazioni difficili;
- performance realtime scarse;
- asset VR troppo densi per essere visualizzati fluidamente;
- oggetti game troppo pesanti e difficili da gestire in produzione.

Preview / Reduce crea una versione più leggera della scansione prima di continuare con UV e bake.

Aiuta anche a rimuovere piccoli artefatti mesh generati da fotogrammetria o acquisizione 3D, come poligoni staccati, vertici isolati e frammenti sospesi.

---

Step 1 crea una preview low-poly ottimizzata dalla scansione high-poly selezionata.

Questo è il primo passaggio importante quando prepari un oggetto scansionato per **VR, AR, videogame, visualizzazione in tempo reale o scene interattive**.

ScanReady prima pulisce i frammenti indesiderati comuni della scansione, poi riduce il modello preservando la forma generale e l'identità visiva della scansione originale.

---

<div class="sr-doc-row" style="display:flex; flex-wrap:wrap; gap:28px; align-items:flex-start; margin-top:24px; margin-bottom:28px;">

<div style="flex:1 1 320px; min-width:260px;">

<h3>Optimize / Reduce</h3>

<p>
Il valore predefinito è <strong>0.10</strong>.
</p>

<p>
Mantiene circa <strong>10% dei poligoni originali</strong>, creando una preview low-poly più leggera con circa <strong>90% di poligoni in meno</strong>.
</p>

<p>
Dopo aver cliccato <strong>Create Lowpoly Preview</strong>, puoi ancora regolare questo valore per provare risultati più leggeri o più dettagliati.
</p>

<p>
Scansioni molto dense con milioni di poligoni possono comunque richiedere tempo di elaborazione.
</p>

<p>
Gli aggiornamenti realtime dipendono dalla complessità della scansione e dalle performance di Blender.
</p>

</div>

<div style="flex:0 0 360px; text-align:center;">
  <p style="margin-top:0;"><strong>Optimize / Reduce</strong></p>
  <img loading="lazy" decoding="async" src="../../img/step1-slider_reduce.gif" alt="Slider Optimize Reduce di ScanReady che aggiorna il valore della preview low-poly" style="width:360px; max-width:100%;">
</div>

</div>

---

## Impostazioni principali

<div class="sr-doc-row" style="display:flex; flex-wrap:wrap; gap:28px; align-items:flex-start;">

<div style="flex:1 1 360px; min-width:260px;">

<h3>Final Faces</h3>

<p>
Imposta il numero target di facce per la mesh low-poly ottimizzata.
</p>

<p>
Usa valori più bassi per asset VR o game leggeri.
</p>

<p>
Usa valori più alti quando l'oggetto deve conservare più dettaglio nella silhouette.
</p>

<h3>Optimize / Reduce</h3>

<p>
Controlla quanto ScanReady riduce la scansione high-poly selezionata.
</p>

<p>
Il valore predefinito è <strong>0.10</strong>, che mantiene circa <strong>10% dei poligoni originali</strong>.
</p>

<p>
Valori più bassi generano asset più leggeri.
</p>

<p>
Valori più alti preservano più dettaglio della forma.
</p>

<h3>Reduction</h3>

<p>
Mostra la percentuale di riduzione corrente in base alle impostazioni di ottimizzazione selezionate.
</p>

</div>

<div style="flex:0 0 320px; text-align:center;">
  <p style="margin-top:0;"><strong>Create Lowpoly Preview</strong></p>
  <img loading="lazy" decoding="async" src="../../img/step1-preview-reduce_optimize.png" alt="Pannello Step 1 Preview Reduce di ScanReady con pulsante Create Lowpoly Preview" style="width:320px; max-width:100%;">
</div>

</div>

---

## View Options

<div style="float:right; width:320px; max-width:42%; margin:0 0 18px 28px; text-align:center;">
  <p style="margin-top:0;"><strong>View Options</strong></p>
  <img loading="lazy" decoding="async" src="../../img/step1-preview-view options.jpg" alt="Pannello View Options di ScanReady con Show Wireframe e Show Checker" style="width:100%; max-width:100%;">
</div>

Nel pannello attuale di ScanReady, **Show Wireframe** e **Show Checker** si trovano prima dello **STEP 1**.

Sono strumenti di preview usati per controllare topologia e leggibilità UV senza cambiare il workflow di bake.

<div style="clear:both;"></div>
---

## Show Wireframe

Mostra la topologia dell'oggetto preview.

Usalo per controllare se la mesh è ancora troppo densa o se è stata ridotta troppo aggressivamente.

<div style="width:100%; text-align:left;">
  <img loading="lazy" decoding="async" src="../../img/step1-wireframe.gif" alt="Preview Show Wireframe di ScanReady su una scansione ottimizzata" style="max-width:820px;width:100%;">
</div>

---

## Show Checker

Mostra una texture checker sulla mesh preview.

Aiuta a controllare densità UV e distorsione texture.

<div style="width:100%; text-align:left;">
  <img loading="lazy" decoding="async" src="../../img/step1-checker.gif" alt="Preview Show Checker di ScanReady su una scansione ottimizzata" style="max-width:820px;width:100%;">
</div>

---

## Checker Mix / Checker UV Scale

<div class="sr-doc-row" style="display:flex; flex-wrap:wrap; gap:28px; align-items:flex-start; margin-bottom:24px;">

<div style="flex:1 1 360px; min-width:260px;">

<h3>Checker Mix</h3>

<p>
Controlla quanto forte appare l'overlay checker sulla superficie del modello.
</p>

<h3>Checker UV Scale</h3>

<p>
Cambia la dimensione dei quadrati checker.
</p>

<p>
Quadrati più piccoli rendono più facile vedere stretching e distorsione UV.
</p>

<p>
Quadrati più grandi sono utili per controlli generali rapidi.
</p>

</div>

<div style="flex:0 0 320px; text-align:center;">
  <p style="margin-top:0;"><strong>Checker Mix / Checker UV Scale</strong></p>
  <img loading="lazy" decoding="async" src="../../img/step1-checker mix-scale.jpg" alt="Controlli Checker Mix e Checker UV Scale di ScanReady" style="width:320px; max-width:100%;">
</div>

</div>

<div style="width:100%; text-align:left; margin-bottom:20px;">
  <img loading="lazy" decoding="async" src="../../img/step1-checker-mix.gif" alt="Controllo Checker Mix di ScanReady che regola la forza dell'overlay checker" style="max-width:820px;width:100%;">
</div>

<p style="font-size:0.9em; opacity:0.75; margin-top:6px;">
Checker Mix regola quanto è visibile l'overlay checker sopra la superficie del modello.
</p>

<div style="width:100%; text-align:left; margin-bottom:20px;">
  <img loading="lazy" decoding="async" src="../../img/step1-checker-scale.gif" alt="Controllo Checker UV Scale di ScanReady che cambia la dimensione dei quadrati checker" style="max-width:820px;width:100%;">
</div>

<p style="font-size:0.9em; opacity:0.75; margin-top:6px;">
Checker UV Scale cambia la dimensione del pattern checker per rendere più facile controllare lo stretching UV.
</p>

---

## Quando rifare la preview

!!! tip "Quando tornare allo Step 1"
    Usa di nuovo **Create Lowpoly Preview** quando cambi densità o vuoi testare una riduzione diversa.

    Se la preview è troppo pesante o troppo semplificata, regola **Optimize / Reduce** o **Final Faces** e crea di nuovo la preview.

    Puoi tornare allo Step 1 in qualsiasi momento. Se sei già nello Step 2 o nello Step 3 e decidi che il modello deve essere più leggero o più dettagliato, cambia qui le impostazioni di riduzione, clicca di nuovo **Create Lowpoly Preview**, poi continua generando UV e bake di nuovo.

<div style="width:100%; text-align:left;">
  <img loading="lazy" decoding="async" src="../../img/step1-cleaner.gif" alt="Pulizia mesh di ScanReady prima della preview low-poly" style="max-width:820px;width:100%;">
</div>

ScanReady pulisce la scansione high-poly selezionata, rimuove rumore mesh comune come poligoni staccati o vertici isolati, poi crea un oggetto preview ottimizzato.

Prima che venga aggiunto il modificatore Decimate, ScanReady può eseguire anche una pulizia **Pre-Decimate Merge** sulla mesh preview duplicata.
Questo aiuta a ridurre poligoni sovrapposti della scansione prima dell'ottimizzazione.

Quando la preview è corretta, continua con:

[Step 2 - UV / Cage](step2.md)

---

## Cosa controllare

Dopo aver creato la preview, controlla:

- silhouette generale;
- bordi importanti e dettagli della forma;
- densità dei poligoni;
- leggibilità del wireframe;
- se la scansione è abbastanza leggera per la piattaforma target;
- se è stata persa troppa informazione visiva.

!!! note "Come leggere la preview"
    Se la preview è troppo pesante, riducila di più.

    Se la preview perde dettagli importanti della forma, aumenta la densità target e creala di nuovo.

---

## Obiettivi di ottimizzazione realtime

Per workflow VR e videogame, l'obiettivo non è solo la qualità visiva.

L'asset deve restare abbastanza leggero per performance realtime fluide.

Una buona preview dovrebbe:

- preservare la forma riconoscibile della scansione originale;
- rimuovere densità inutile della scansione;
- migliorare la risposta del viewport di Blender;
- essere adatta alla generazione UV;
- essere pronta per il texture bake nello step successivo.

---


---

## Mesh creata alla fine dello Step 1

<div class="sr-doc-row" style="display:flex; flex-wrap:wrap; gap:28px; align-items:center; margin:20px 0 28px;">
<div style="flex:1 1 320px; min-width:260px;">
<p>La mesh creata alla fine dello Step 1 riceve il prefisso <strong>1_</strong>.</p>
<p><strong>1_NomeMesh_preview</strong> identifica la mesh preview ottimizzata, usata come base per gli step successivi.</p>
</div>
<div style="flex:0 0 300px; text-align:center;"><img src="../../img/outliner-preview.jpg" alt="Mesh preview dello Step 1 nell'Outliner" style="width:100%; max-width:300px;" loading="lazy" decoding="async"></div>
</div>
