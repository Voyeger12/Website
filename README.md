# Metrorealms: Gaming News & Review Webseite

Dies ist ein Frontend-Portfolio-Projekt, das eine fiktive Webseite für Gaming-News, -Reviews und -Guides darstellt. Es wurde von Grund auf mit HTML, CSS und JavaScript erstellt.

## Features

* Vollständig responsives Design für Desktop & Mobile
* Interaktive Hover-Effekte und Animationen
* Funktionierender Cookie-Banner mit `localStorage`
* Simuliertes Kontaktformular mit Frontend-Validierung
* Filter, Sortierung und Seitennavigation für die Artikellisten
* Einbettung von externen Inhalten (Google Fonts, YouTube)

## Verwendete Technologien

* HTML5 (Semantisches Markup)
* CSS3 (Flexbox, Grid, Variablen, Animationen)
* Vanilla JavaScript (DOM Manipulation, Events, localStorage)

## Live-Demo

[Metrorealms auf GitHub Pages](https://voyeger12.github.io/Website/)

## Lokal ansehen

Die Website besteht aus statischen Dateien. Zum lokalen Ausprobieren mit Python 3 im Repository-Ordner einen HTTP-Server starten und [localhost:8000](http://localhost:8000/) im Browser öffnen.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

[`index.html`](index.html) ist der Einstiegspunkt. [`script.js`](script.js) verwaltet die gespeicherte Cookie-Banner-Auswahl, [`news-filter.js`](news-filter.js) verarbeitet die statischen Artikelkarten und [`contact.js`](contact.js) zeigt nach Absenden des Demoformulars eine lokale Bestätigung. Externe Bilder, Schriftarten und Videos werden aus dem Internet geladen.

Als kurzer Funktionstest eignen sich der Cookie-Banner nach einem Reload, der Kategoriefilter auf der Newsseite und das Kontaktformular. Das Repository enthält keine automatisierte Testsuite.
