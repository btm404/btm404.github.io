# Calculators, Tools & Games

*Döner mit alles – Internet ohne Kekse.*

Übersichtsseite von tangomike. Alles an einem Ort: nützliche Rechner, kleine
Werkzeuge und Spiele, ganz ohne Datenkraken, Tracking und Werbung. Ein einzelnes HTML-Dokument, ohne
Server, ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/

---

## Was die Seite kann

| Bereich | Funktion |
|---------|----------|
| **Verzeichnis** | Nach Kategorien gegliedert (Rechner & Werkzeuge, Spiele); je Anwendung eine Schaltfläche mit Symbol, Name und Kurzbeschreibung; ein Klick öffnet die Anwendung. Die neueste Anwendung trägt einen „NEU“-Stempel. |
| **Schnellsuche** | Die Lupe oben links öffnet ein Suchfeld; schon beim Tippen bleiben nur passende Einträge stehen (Name, Beschreibung und Stichworte, ohne Rücksicht auf Groß- und Kleinschreibung oder Umlaut-Schreibweise wie „ä“/„ae“). Escape leert das Feld. Nichts wird gespeichert oder übertragen. |
| **Ich vertraue auf** | Unter den Kategorien zwei Links zu datenschutzfreundlichen Diensten (DuckDuckGo, Proton); unbezahlt, ohne Logos, öffnen in einem neuen Tab, ohne Weitergabe der Herkunftsseite. |
| **Anzeige anpassen** | Über das Zahnrad oben rechts lassen sich „Ich vertraue auf“ und die Kategorien ein- und ausblenden und die Darstellung wählen (Auto, Tag, Nacht); standardmäßig ist alles sichtbar und die Darstellung folgt dem Gerät. Die Auswahl wird nicht gespeichert. |
| **Nachtmodus** | Dunkles Design „Kartentisch bei Nacht“, automatisch bei eingeschaltetem Dunkelmodus des Geräts. |
| **Über btm404** | Das Strichmännchen ganz unten führt zur Seite „Über btm404“ (https://btm404.github.io/About/). |
| **Datenschutz** | Zentraler Datenschutzhinweis für alle Anwendungen (Abschnitt `#datenschutz`). |
| **404-Seite** | Bei falscher Adresse (z. B. Groß- und Kleinschreibung) erscheint eine eigene Seite mit Links zu allen Anwendungen; Darstellung ebenfalls über das Zahnrad wählbar. |
| **App-Ansicht** | Über „Zum Home-Bildschirm“ öffnet sich die Seite ohne Adressleiste (Web-App-Manifest, ohne Offline-Speicher). |

Die aktuellen Einträge stehen auf der Seite selbst.

---

## Bedienung

Eintrag antippen oder anklicken – die jeweilige Anwendung öffnet sich im selben
Tab; Links unter „Ich vertraue auf“ öffnen in einem neuen Tab. Die Lupe öffnet
die Schnellsuche, das Zahnrad blendet einzelne Bereiche aus und wählt die
Darstellung. Die Seite funktioniert auch ohne JavaScript: Dann fehlt nur die
Lupe, alle Einträge bleiben sichtbar. Sie speichert und überträgt keine Daten.
Manche Browser bauen von sich aus schon vor dem Anklicken eine Verbindung zu
verlinkten Seiten auf; die Seite bittet per `x-dns-prefetch-control`, darauf zu
verzichten, kann es aber nicht erzwingen.

---

## Annahmen & Grenzen

Privates, nicht kommerzielles Angebot. Die verlinkten Rechner liefern
unverbindliche Modellrechnungen; Einzelheiten stehen in der jeweiligen
Anwendung. Empfehlungen sind unbezahlt; für Inhalte externer Seiten sind deren
Anbieter verantwortlich.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS, keine Frameworks; JavaScript nur für die Schnellsuche. Dazu `404.html`.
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

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
