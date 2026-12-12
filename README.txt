# Katzen-Tagebuch – Startpaket

Enthalten ist eine installierbare Web-App (PWA) für Perry, Simba und Nala.

## Funktionen
- Fütterungen einzeln erfassen: Futtersorte und Menge (Nichts / Wenig / Viel)
- Gesundheitsereignisse einzeln erfassen: Erbrechen, Beschaffenheit, Häufigkeit, Durchfall und Notizen
- Verlauf nach Katze und Monat filtern
- Wochen- und Monatsstatistik
- Futterauswertung: Anteil der Fütterungen mit „Viel“ je Futtersorte
- JSON-Export und -Import zur Datensicherung
- Offline-Nutzung nach dem ersten Laden

## Wichtig zur Installation auf dem iPhone
Eine PWA muss über eine HTTPS-Adresse bereitgestellt werden, damit iOS sie zuverlässig zum Home-Bildschirm hinzufügen kann. Das ZIP enthält die fertigen Dateien, ist aber noch nicht öffentlich gehostet.

1. Lade den ZIP-Inhalt auf einen HTTPS-Webhost (z. B. GitHub Pages oder einen anderen statischen Webhost).
2. Öffne die HTTPS-Adresse in Safari auf dem iPhone.
3. Tippe auf „Teilen“ → „Zum Home-Bildschirm“ → „Hinzufügen“.

## Datenspeicherung
Die Einträge werden lokal im Browser auf dem jeweiligen Gerät gespeichert (localStorage). Es gibt keine automatische Cloud-Synchronisierung und aktuell keinen gemeinsamen Datenzugriff auf mehreren Geräten. Bitte regelmäßig über „Mehr → Daten exportieren“ eine Sicherung erstellen.

## Hinweis
Dies ist eine erste funktionsfähige Version. Vor einer produktiven Nutzung sollten Bedienung und Datensicherung getestet werden.
