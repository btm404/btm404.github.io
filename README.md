# Calculators, Tools & Games

*Döner mit alles – Internet ohne Kekse.*

Übersichtsseite von tangomike. Alles an einem Ort: nützliche Rechner, kleine
Werkzeuge und Spiele, ganz ohne Datenkraken, Tracking und Werbung. Ein einzelnes
HTML-Dokument, ohne Server, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/

---

## Was die Seite kann

| Bereich | Funktion |
|---------|----------|
| **Kopf** | Oben links Menü und Lupe, rechts das Zahnrad; darunter ein Gruß zur Jahreszeit, das Logo btm404 und der Titel. |
| **Gruß** | Wechselt nach Datum: „Frohe Weihnachten“ (1. Advent bis 26.12.), „Guten Rutsch“ (27.–31.12.), „Frohes neues Jahr“ (1.–13.1.), „Kölle Alaaf“ (11.11. sowie 14.1. bis Aschermittwoch), „Frohe Ostern“, „Frohe Pfingsten“; sonst „Übersicht“. |
| **Deko** | Wechselt nach Datum: Schneefall, Weihnachtsmütze und Sterne (15.11.–26.12.), Feuerwerk und Partyhut (27.12.–13.1.), Konfetti und Karnevalsmütze (14.1. bis Aschermittwoch), Hasenohren und Ostereier (drei Wochen vor bis Mittwoch nach Ostern); sonst keine. |
| **Abreißkalender** | Zahl, Wochentag und Monat des Tages; darunter gesetzliche Feiertage (Deutschland, NRW), Brauchtums- und christliche Tage sowie ausgewählte Gedenk- und Aktionstage. |
| **Begrüßung** | Über den Einträgen eine zur Uhrzeit passende Begrüßung mit einem Spruch, bei jedem Aufruf zufällig gewählt. |
| **Verzeichnis** | Nach Kategorien gegliedert (Rechner & Werkzeuge, Spiele); je Anwendung eine Schaltfläche mit Symbol, Name und Kurzbeschreibung. Je Kategorie stehen die ersten drei Einträge und die neueste Anwendung (mit „NEU“-Stempel) offen; der Rest klappt über einen Pfeil auf. Die Schnellsuche findet auch eingeklappte Einträge. |
| **Zufallsspiel** | Ein Knopf am Anfang der Spiele öffnet ein zufällig gewähltes Spiel. |
| **Menü** | Die drei Striche oben links klappen eine kurze Liste aller Anwendungen auf. |
| **Schnellsuche** | Die Lupe öffnet ein Suchfeld; schon beim Tippen bleiben nur passende Einträge stehen (Name, Beschreibung und Stichworte, ohne Rücksicht auf Groß- und Kleinschreibung oder Umlaut-Schreibweise wie „ä“/„ae“). Escape leert das Feld. |
| **Ich vertraue auf** | Unter den Kategorien drei Links zu datenschutzfreundlichen Diensten (DuckDuckGo, Proton, Quad9); unbezahlt, ohne Logos, öffnen in einem neuen Tab, ohne Weitergabe der Herkunftsseite. |
| **Anzeige anpassen** | Über das Zahnrad lassen sich „Ich vertraue auf“ und die Kategorien ein- und ausblenden und die Darstellung wählen (Auto, Tag, Nacht). Die Auswahl wird nicht gespeichert. |
| **Nachtmodus** | Dunkles Design „Kartentisch bei Nacht“, automatisch bei eingeschaltetem Dunkelmodus des Geräts. |
| **Über btm404** | Das Strichmännchen über dem Schlusssatz führt zur Seite „Über btm404“ (https://www.btm404.de/About/). |
| **Kontakt** | Im Fuß: „Kontakt, Lob und Tadel“ per E-Mail an operator@btm404.de. |
| **Datenschutz** | Zentraler Datenschutzhinweis für alle Anwendungen (Abschnitt `#datenschutz`); der erste Absatz steht sichtbar, der Rest ist aufklappbar und öffnet sich beim Aufruf über `#datenschutz` von selbst. |
| **404-Seite** | Bei falscher Adresse (z. B. Groß- und Kleinschreibung) erscheint eine eigene Seite mit Links zu allen Anwendungen. |
| **App-Ansicht** | Über „Zum Home-Bildschirm“ öffnet sich die Seite ohne Adressleiste (Web-App-Manifest, ohne Offline-Speicher). |

---

## Bedienung

Eintrag antippen oder anklicken – die jeweilige Anwendung öffnet sich im selben
Tab; Links unter „Ich vertraue auf“ öffnen in einem neuen Tab. Gruß, Deko, Kalender und
Begrüßung richten sich nach Datum und Uhrzeit des Geräts. Die Seite funktioniert
auch ohne JavaScript: Dann fehlen Lupe, Deko, Kalender, Begrüßung und Zufallsknopf, der
Gruß lautet „Übersicht“, alle Einträge bleiben erreichbar. Die Seite speichert und
überträgt keine Daten. Manche Browser bauen von sich aus schon vor dem Anklicken
eine Verbindung zu verlinkten Seiten auf; die Seite bittet per
`x-dns-prefetch-control`, darauf zu verzichten, kann es aber nicht erzwingen.

---

## Annahmen & Grenzen

Privates, nicht kommerzielles Angebot. Die verlinkten Rechner liefern
unverbindliche Modellrechnungen; Einzelheiten stehen in der jeweiligen
Anwendung. Empfehlungen sind unbezahlt; für Inhalte externer Seiten sind deren
Anbieter verantwortlich.

Der Kalender rechnet offline: bewegliche Tage aus dem Ostersonntag (Osterformel
nach Gauß, geprüft für 2026–2035), wochentagsgebundene Tage nach Regel. Gedenk-
und Aktionstage: nur Datum und Name, eigene Auswahl harmloser, unpolitischer
Tage, abgeglichen mit der Wikipedia-Seite „Liste von Gedenk- und Aktionstagen“
(Stand 19.12.2026), kuriose Tage nach der Übersicht „Kuriose Feiertage“ von
karrierebibel.de (Stand 20.12.2026). Zufall für Begrüßung und Zufallsspiel über
`crypto.getRandomValues` mit Verwerfungsverfahren.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks; JavaScript nur für Schnellsuche, Gruß, Deko, Kalender, Begrüßung, Zufallsspiel, das Aufklappen des Datenschutzes und den Installationsknopf. Dazu `404.html`.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- `manifest.json` für die App-Ansicht; `og.png` ist das Vorschaubild für Messenger, `apple-touch-icon.png`, `icon-192.png` und `icon-512.png` sind die Symbole für den Home-Bildschirm aller Seiten.
- Schriften als Teilmenge direkt eingebettet; keine externen Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten, auch an Logo, Favicon, Grafiken, Texten,
Gestaltung und den Zeichen „btm404“ und „tangomike“. Siehe [LICENSE](LICENSE).
