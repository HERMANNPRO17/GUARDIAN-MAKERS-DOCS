# GUARDIAN MAKERS 1.2.1

**Versione definitiva · Final version — 6 dicembre / December 2026**

Monitoraggio ambientale per spazi maker e stampa 3D. Environmental monitoring for maker spaces and 3D printing.

## Documentazione / Documentation

| Lingua / Language | Manuale / Manual | Presentazione / Presentation | PowerPoint | Cablaggi / Wiring |
|---|---|---|---|---|
| Italiano | [PDF](docs/it/GUARDIAN_Manuale_IT.pdf) | [PDF](docs/it/GUARDIAN_Presentazione_IT.pdf) | [PPTX](docs/it/GUARDIAN_Presentazione_IT.pptx) | [PDF](docs/it/GUARDIAN_Cablaggi_IT.pdf) · [CSV](docs/it/GUARDIAN_Cablaggi_IT.csv) |
| English | [PDF](docs/en/GUARDIAN_Manual_EN.pdf) | [PDF](docs/en/GUARDIAN_Presentation_EN.pdf) | [PPTX](docs/en/GUARDIAN_Presentation_EN.pptx) | [PDF](docs/en/GUARDIAN_Cablaggi_EN.pdf) · [CSV](docs/en/GUARDIAN_Cablaggi_EN.csv) |

Manuali di 60 pagine; presentazioni di 45 slide. Copertina PowerPoint in ambiente scuro, PCB con dicitura BME280 e nuove fotografie dell'interfaccia inglese. Cablaggi distinti per connettore, pin, colore, funzione e destinazione.

60-page manuals and 45-slide presentations. Dark studio PowerPoint cover, PCB visualisation labelled BME280 and new English-interface photographs. Wiring tables distinguish connector, pin, colour, function and destination.

## Configurazione / Configuration

Freenove ESP32-S3, Sensirion SEN69C, BME280, PCB GUARDIAN POWER e contenitore con guide. La conversione HCHO usa pressione locale BME280 e temperatura SEN69C; quota e pressione stimata al livello del mare sono separate. La nota OMS riguarda la media HCHO su 30 minuti.

Freenove ESP32-S3, Sensirion SEN69C, BME280, GUARDIAN POWER PCB and an enclosure with PCB guides. HCHO conversion uses local BME280 pressure and SEN69C temperature; altitude and estimated sea-level pressure are separate. The WHO HCHO reference applies to a 30-minute average.

Stampanti collegate al progetto: **A1, X2D e X1 Carbon**. Due profili configurabili, una sola stampante monitorata alla volta. Printers connected to the project: **A1, X2D and X1 Carbon**. Two configurable profiles; one printer monitored at a time.

Alimentazione USB laterale: rosso +5 V, arancione GND. Il rosso del cavo Freenove P5.1 è invece GND. Usare una sola sorgente di alimentazione.

Side USB supply: red +5 V, orange GND. The red Freenove P5.1 wire is GND. Use one power source at a time.

![PCB GUARDIAN POWER BME280](assets/PCB_BME280_fotografica.png)

Visualizzazione fotografica della PCB con serigrafia BME280 corretta nell'immagine; non sostituisce i file di fabbricazione. Photographic PCB visualisation with corrected BME280 labels; it does not replace manufacturing files.

Il firmware e i file tecnici PCB restano nel repository privato. Firmware and PCB design files remain private.

[Indice documenti / Document index](docs/README.md) · [Cronologia / Changelog](CHANGELOG.md) · [Condizioni / Notice](NOTICE.md)

GUARDIAN è un monitor ambientale: la versione definitiva non costituisce una certificazione metrologica. GUARDIAN is an environmental monitor: final release status is not metrological certification.
