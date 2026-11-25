# iKreisel – Web-App-Prototyp

Responsive Web-App für einen privaten C2C-Marktplatz ausschließlich für gebrauchte iPhones.

## Aktueller Stand
- Mobile-first Landingpage und Navigation
- Beispielangebote mit Suche, Modellfilter und Sortierung
- Inseratformular (lokale Demo, kein Backend)
- iGarage-Servicebereich und Anfrageformular (noch kein Versand)
- PWA-Manifest als Installationsgrundlage

## Lokal starten
Die App ist statisch. `index.html` kann direkt geöffnet oder über einen statischen Webserver bereitgestellt werden.

## Deployment
Das Repository kann in Vercel als neues Projekt importiert werden. Framework Preset: Other; Build Command leer lassen; Output Directory: `.`.

## Noch nicht produktiv
Es gibt noch keine Nutzerkonten, Datenbank, echten Inserate, Bilderuploads, Chat, Zahlung, Versand, Verifikation oder E-Mail-Versand. Alle Produktdaten sind Beispieldaten. Vor Livebetrieb müssen insbesondere Backend, Datenschutz, Impressum, AGB, Plattform- und Zahlungsprozesse ergänzt werden. iGarage-Preise sind noch nicht integriert und müssen anhand der aktuellen Preisliste ergänzt werden.