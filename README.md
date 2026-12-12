# GUARDIAN MAKERS
### Segui la stampa. Scopri come cambia il tuo ambiente. / Follow your print. See how your environment changes.

**Monitoraggio ambientale per maker e stampa 3D · Versione definitiva 1.2.1**

[Italiano](#italiano) · [English](#english) · [Manuali e presentazioni](#documentazione--documentation)

<a id="italiano"></a>
## Il tuo prossimo progetto comincia dall’ambiente in cui lo realizzi

Controlli il primo layer, scegli il materiale, perfezioni ogni dettaglio. Ma mentre la stampante lavora per ore, quanto conosci l’ambiente intorno a te?

**GUARDIAN MAKERS nasce per portare sul banco di ogni maker una visione più completa dell’aria del proprio spazio di lavoro.** Riunisce misure ambientali, grafici e avvisi in un’interfaccia touch: un punto di osservazione accanto alle tue stampanti, da consultare durante tutta la giornata.

![GUARDIAN MAKERS — panoramica delle misure ambientali](assets/Screen_EN_1_ottimizzata.png)

### Il cuore del progetto: l’ambiente durante la stampa

**La stampa procede. Ma come cambia l’aria mentre il tuo oggetto prende forma?** È qui che GUARDIAN esprime la sua funzione più interessante: affiancare il monitoraggio ambientale al lavoro della stampante e aiutarti a leggere ciò che accade nel tempo.

**Grafici da esplorare.** Seleziona un parametro e osservane l’andamento su **2, 6, 12 o 24 ore**. Una lettura è un istante; una curva racconta quando compare una variazione, quanto dura e come evolve nel corso della giornata.

**Un’analisi dedicata alla stampa.** Dalla pagina stampante, la funzione **ANALISI** riunisce i valori **prima della stampa, medi e di picco**, in base ai campioni disponibili. Puoi osservare la sessione e confrontare le variazioni dei parametri ambientali con il lavoro in corso. Le registrazioni CSV su microSD permettono di approfondire e confrontare sessioni successive, annotando materiale e condizioni del laboratorio.

**Un esempio da provare:** osserva l’ambiente prima di iniziare, segui i grafici durante il lavoro e consulta media e picchi della sessione. Ripeti l’osservazione dopo un ricambio d’aria: quali differenze emergono? Sono osservazioni dell’ambiente, non una misura isolata delle emissioni della stampante.

### La pagina PRINTER 3D: la stampa ha il suo spazio

GUARDIAN dedica una pagina alla stampante attiva, alle informazioni sul lavoro e all’accesso all’analisi ambientale della stampa.

- **Con anteprima:** quando il profilo è abilitato e il file 3MF è accessibile, l’immagine del modello rende immediatamente riconoscibile il lavoro che stai seguendo. Nella configurazione documentata, l’anteprima è abilitata per A1.
- **Con anteprima non disponibile:** la pagina mantiene il suo ruolo di monitoraggio della stampante e di accesso ad ANALISI anche senza l’immagine del modello. Nella configurazione documentata, l’anteprima è disabilitata per X2D; sugli altri profili la disponibilità dipende dalla configurazione e dall’accesso al file. Un’anteprima assente non significa che la stampa sia ferma.

**Il punto di forza è questo: seguire insieme il progetto che stai stampando e l’ambiente in cui lo realizzi.**

### Perché un maker dovrebbe monitorare il proprio laboratorio

Un progetto riuscito merita attenzione anche all’ambiente in cui prende forma. Misurare ti permette di osservare cosa cambia durante una sessione di lavoro, dopo un ricambio d’aria o tra momenti diversi della giornata.

Un solo numero racconta solo una parte della storia. **Particolato, CO₂, indici dei gas, temperatura e umidità offrono prospettive diverse:** guardarli insieme aiuta a riconoscere variazioni che altrimenti passerebbero inosservate.

GUARDIAN invita ad applicare all’ambiente lo stesso metodo che usi nei tuoi progetti: **osservare, confrontare, capire.**

### Tante informazioni, un unico sguardo

- **Particolato PM1, PM2.5, PM4 e PM10:** segui l’andamento delle concentrazioni rilevate.
- **CO₂ e formaldeide (HCHO):** due misure distinte nella panoramica ambientale.
- **Indici VOC e NOx:** osserva le variazioni degli indici forniti dal sensore.
- **Temperatura, umidità e pressione:** aggiungi contesto alle misure del tuo laboratorio.
- **Grafici, avvisi e interfaccia in italiano e inglese:** passa dalla lettura del momento all’osservazione nel tempo.

Il progetto unisce **Sensirion SEN69C, BME280 e Freenove ESP32-S3**, con PCB dedicata e contenitore stampato in 3D. È pensato da maker, per maker: anche la costruzione fa parte della sua storia.

### Riferimenti documentati, una lettura consapevole

**I riferimenti OMS presenti nel progetto non sono numeri scelti a caso:** derivano dalle linee guida dell’**Organizzazione Mondiale della Sanità**, con attenzione all’inquinante e al periodo di mediazione a cui si riferiscono.

Le fonti comprendono le [linee guida OMS sulla qualità dell’aria del 2021](https://www.who.int/publications/i/item/9789240034228) e le [linee guida OMS per l’aria interna del 2010](https://www.who.int/publications/i/item/9789289002134), che includono la formaldeide.

Il progetto distingue questi riferimenti dalle soglie personali e dagli indici dei sensori. Un riferimento basato su una media nel tempo va interpretato su quella media: **non tutte le soglie visualizzate sono limiti OMS, né una singola lettura certifica la sicurezza dell’aria.**

Tarature, criteri di confronto, funzionamento e dettagli tecnici sono approfonditi nei manuali allegati.

### Accanto alle tue stampanti

Nel progetto sono state connesse **A1, X2D e X1 Carbon**. GUARDIAN dispone di due profili configurabili e monitora una stampante alla volta, affiancando le informazioni di stampa alla panoramica ambientale.

**Che cosa potresti scoprire osservando il tuo laboratorio per un’intera giornata?**

[Esplora la presentazione →](docs/it/GUARDIAN_Presentazione_IT.pdf)  
[Scopri come è costruito e come funziona →](docs/it/GUARDIAN_Manuale_IT.pdf)

---

<a id="english"></a>
## Your next project starts with the space around you

You watch the first layer, choose your material and refine every detail. But while the printer runs for hours, how well do you know the environment around it?

**GUARDIAN MAKERS brings a broader view of workshop air to the maker’s bench.** Environmental readings, charts and alerts come together on a touchscreen: a companion beside your printers that you can check throughout the day.

### The heart of the project: your environment during a print

**Your print is progressing. How is the air changing while your object takes shape?** This is where GUARDIAN becomes especially useful: bringing environmental monitoring alongside the printer’s work and helping you explore changes over time.

**Charts to explore.** Choose a parameter and view its trend over **2, 6, 12 or 24 hours**. A reading captures a moment; a curve shows when a change appears, how long it lasts and how it develops throughout the day.

**Dedicated print analysis.** From the printer page, **ANALYSIS** brings together **before-print, average and peak values**, based on the samples available. Observe the session and compare environmental changes with the work in progress. CSV recordings on microSD support further exploration and comparisons between sessions, with notes on material and workshop conditions.

**Try this:** observe the room before starting, follow the charts during the print, then review the session’s averages and peaks. Repeat after airing the room: what differences emerge? These are observations of the environment, not an isolated measurement of printer emissions.

### The 3D PRINTER page: a dedicated view of your print

GUARDIAN gives the active printer its own page, with job information and access to environmental print analysis.

- **With preview:** when enabled for the profile and an accessible 3MF is available, the model image makes the job immediately recognisable. Preview is enabled for A1 in the documented configuration.
- **With preview unavailable:** the page still provides printer monitoring and access to ANALYSIS without the model image. Preview is disabled for X2D in the documented configuration; availability on other profiles depends on configuration and file access. A missing preview does not mean printing has stopped.

**This is GUARDIAN’s defining feature: following both the object you are making and the environment where you make it.**

### Why environmental monitoring belongs in a maker’s workshop

A successful project deserves attention to the space where it takes shape. Measuring lets you observe changes during a work session, after airing the room or at different times of day.

One number tells only part of the story. **Particles, CO₂, gas indices, temperature and humidity offer different perspectives:** viewing them together helps reveal changes that might otherwise go unnoticed.

GUARDIAN brings the same approach you use in your projects to your surroundings: **observe, compare, understand.**

### More information at a glance

- **PM1, PM2.5, PM4 and PM10:** follow changes in measured particle concentrations.
- **CO₂ and formaldehyde (HCHO):** two separate readings in the environmental overview.
- **VOC and NOx indices:** track changes in the indices reported by the sensor.
- **Temperature, humidity and pressure:** add context to your workshop readings.
- **Charts, alerts and an Italian/English interface:** move from current readings to trends over time.

The project combines **Sensirion SEN69C, BME280 and Freenove ESP32-S3**, a dedicated PCB and a 3D-printed enclosure. Built by makers, for makers, it has a story worth exploring inside as well as on screen.

### References with a documented basis

**The WHO references used in the project are not arbitrary numbers.** They come from **World Health Organization** guidelines and must be read with their specific pollutant and averaging period in mind.

Sources include the [2021 WHO global air quality guidelines](https://www.who.int/publications/i/item/9789240034228) and the [2010 WHO indoor air quality guidelines](https://www.who.int/publications/i/item/9789289002134), which cover formaldehyde.

The project distinguishes these references from personal thresholds and sensor indices. A time-averaged reference applies to that average: **not every displayed threshold is a WHO limit, and a single reading does not certify air safety.**

Calibration, comparison methods, operation and technical details are covered in the attached manuals.

### Beside your printers

**A1, X2D and X1 Carbon** have been connected in this project. GUARDIAN offers two configurable profiles and monitors one printer at a time, bringing printing information alongside the environmental overview.

**What could you discover by watching your workshop over a full day?**

[Explore the presentation →](docs/en/GUARDIAN_Presentation_EN.pdf)  
[Discover the build and how it works →](docs/en/GUARDIAN_Manual_EN.pdf)

---

## Documentazione / Documentation

| Lingua / Language | Manuale / Manual | Presentazione / Presentation | PowerPoint | Cablaggi / Wiring |
|---|---|---|---|---|
| Italiano | [PDF](docs/it/GUARDIAN_Manuale_IT.pdf) | [PDF](docs/it/GUARDIAN_Presentazione_IT.pdf) | [PPTX](docs/it/GUARDIAN_Presentazione_IT.pptx) | [PDF](docs/it/GUARDIAN_Cablaggi_IT.pdf) · [CSV](docs/it/GUARDIAN_Cablaggi_IT.csv) |
| English | [PDF](docs/en/GUARDIAN_Manual_EN.pdf) | [PDF](docs/en/GUARDIAN_Presentation_EN.pdf) | [PPTX](docs/en/GUARDIAN_Presentation_EN.pptx) | [PDF](docs/en/GUARDIAN_Cablaggi_EN.pdf) · [CSV](docs/en/GUARDIAN_Cablaggi_EN.csv) |

Manuali di 65 pagine e presentazioni di 51 slide. / 65-page manuals and 51-slide presentations.

### Installazione di GUARDIAN 1.2.1 con Arduino IDE

[Guida illustrata in italiano · 8 pagine](docs/it/GUARDIAN_Arduino_LVGL_IT.pdf) · [Scarica il kit LVGL (ZIP)](docs/it/GUARDIAN_Kit_Arduino_LVGL_IT.zip)

Per configurare LVGL 9.5.0 segui le pagine 3 e 4 di questa guida aggiornata. Copia `lv_conf.h` in `libraries/lvgl/src` nella cartella degli sketch. Questa procedura sostituisce le indicazioni di pagina 17 del manuale italiano.

Il kit contiene la guida, la configurazione LVGL, la licenza e lo sketch di verifica. **Usa solo Verifica (Ctrl+R) per Verifica_LVGL.ino.** Il firmware di GUARDIAN è fornito separatamente.

Il firmware e i file tecnici PCB restano nel repository privato. / Firmware and PCB design files remain private.

[Indice documenti / Document index](docs/README.md) · [Cronologia / Changelog](CHANGELOG.md) · [Condizioni / Notice](NOTICE.md)
