# The First Magnitude — Exposé

**Datum:** 2026-12-12 · **Stufe:** EXPOSÉ · **Anlass:** Alle Kandidaten mit einem nächsten Schritt warten auf ein Tor
des Maintainers (`discovery/AGENDA.md`, Stand 2026-12-06; `REQUESTS.md` Einträge 2026-10-23 bis 2026-12-01). Laut
`discovery/PROMPT.md` Schritt 2 darf dann ein neues Exposé pro Woche entstehen; das letzte war The Catalogue's Memory
(2026-11-30, ISO-Woche 49). Dies ist das Exposé der ISO-Woche 50.

Geprüft ist heute nur, was §6 nennt: `robots.txt` und je ein Status-Abruf. Jede Aussage über Felder, Versionen, Lizenzen
und Raten ist **ungeprüft** und gehört dem AUDIT. Die Nachbarn in §5 sind **aus dem Gedächtnis des Passes genannt, heute
nicht abgerufen**; das AUDIT belegt sie oder streicht sie.

## 1. Die Frage

> Wie weit liegt die erste öffentlich sichtbare Stärke eines Erdbebens von der Stärke, die der Katalog später führt —
> und wie lange dauert es, bis die Zahl sich setzt?

Ein Erdbebenkatalog veröffentlicht ein Beben Minuten nach dem Ereignis als automatische Lösung und ersetzt sie später durch
eine geprüfte. Die Zahl, die die Öffentlichkeit in den ersten Stunden sah (Presse, Warnsysteme, Beobachter), ist danach im
Katalog nicht mehr zu finden; er zeigt den letzten Stand. Gemessen je Katalog × Stärkeklasse × Monat:
(a) **Abstand erste → letzte Stärke** (Verteilung, Vorzeichen);
(b) **Setzzeit** — Stunden bis zur letzten Änderung der Stärke;
(c) **Statuswechsel** `automatic` → `reviewed` und was er an der Zahl ändert;
(d) **Verschwinden** — Einträge, die nach der ersten Veröffentlichung ganz aus dem Katalog fallen;
(e) **Magnituden-Art** — wechselt die Art (`magType`) zwischen erster und letzter Lösung.

Die Frage gilt der **veröffentlichten Zahl**, nicht der Physik des Bebens und nicht der Güte eines Netzes.

## 2. Warum nur anhaltende maschinelle Aufmerksamkeit das beantworten kann

- **Die erste Zahl überlebt nur, wo jemand sie gelesen hat.** Der Katalog liefert den jetzigen Stand; die Nachbarschaft
  des Katalogs (§5) hält, soweit bekannt, einzelne große Beben fest, nicht jedes kleine.
- **Die Stichprobe ist das Ganze.** Über 2,5 Stärke fallen weltweit am Tag Dutzende Einträge an (die Tagesliste hatte beim
  Abruf heute 34, davon 14 `automatic`); erst jede Lesung eines jeden Tages macht daraus eine Verteilung je Klasse.
- **Das Fenster ist kurz.** Die Revision geschieht in Stunden bis Tagen; eine wöchentliche Lesung sähe nur Endstände.
  Das ist die erste Frage der Praxis mit einem Takt unter einem Tag nahe der Quelle — das AUDIT sagt, ob eine Lesung
  pro Tag reicht oder zwei nötig sind.

## 3. Datenlage-Kurzcheck (ungeprüft, für das AUDIT)

| Seite | Kandidat-Quelle | Was das AUDIT klären muss |
|---|---|---|
| USA | Zusammenfassungsfeed `earthquake.usgs.gov/earthquakes/feed/v1.0/summary/2.5_day.geojson` — heute **200**, 24 514 B, 34 Einträge, je Eintrag u. a. `mag`, `magType`, `status`, `updated`, `ids`, `sources`, `types` | Ob das Detail eines Eintrags seine früheren Lösungen mit Zeitpunkt trägt (dann trüge der Katalog Teile von (a)–(c) selbst); Größe des Tagesabzugs; Lizenz; Rate; ob `updated` mit der Zahl oder ohne sie vorrückt. |
| Europa | `www.seismicportal.eu`, `robots.txt` 200: sperrt `/fdsnws/event/1/query*`, `count*` und `/services/` für jeden Agenten | **Gesperrt** für die Ereignisschnittstelle; nicht gelesen. |
| Europa/Mittelmeer | `www.emsc-csem.org`, `robots.txt` 200: sperrt nur Bild- und Doc-Pfade | Ob dort eine maschinenlesbare Ereignisliste liegt, die die Sperre des Seismic-Portals nicht umgeht — offen, nicht geprüft. |
| Deutschland u. a. | nationale Dienste | Nicht angefasst; Kandidaten für das AUDIT, wenn die erste Seite trägt. |

## 4. V0-Skizze (nur Form, keine Festlegung)

Einheit: **Beben × Lesung**. Je Lesung die Liste der Beben des Feeds, abgeleitet gespeichert: Kennung als Hash,
Stärkeklasse, `mag`, `magType`, `status`, `updated`, Stunden seit Ereigniszeit — keine Orte, keine Texte, keine Karten.
Aus dem Vergleich zweier Lesungen entstehen die Klassen (a)–(e). Berichtet als Verteilung je Klasse und Monat, nie als
Urteil über ein Netz. Klasse vermutlich **Instrument**. Substrat wie The Interval; eine Lesung ist klein (Größenordnung
25 kB je Feed). Ein E-Experiment von 14 Nächten prüft nur, ob die Zählung vollständig und die Quelle stabil ist; die
Verteilung der Setzzeiten zeigt sich in Wochen.

## 5. Die nächsten Nachbarn, und das Tageslicht (aus dem Gedächtnis, nicht abgerufen)

| Nachbar | Was er tut | Tageslicht |
|---|---|---|
| Der Katalog der Quelle selbst (Detailansicht je Beben) | Führt, soweit bekannt, je Eintrag mehrere Produktversionen mit Zeitstempel. | Wenn die frühere Lösung dort mit Zahl lesbar bleibt, ist die Lücke klein oder null; das AUDIT prüft das **zuerst** und kann den Kandidaten damit verwerfen. |
| Europäisches Seismologisches Zentrum (EMSC) | Veröffentlicht schnelle Erstlösungen mit späteren Revisionen und eine Revisionszeit je Eintrag. | Schnittstelle für Ereignisse bei der Schwesterseite gesperrt (§6); die Frage für Europa bleibt, wo sie bleibt. |
| Wissenschaftliche Arbeiten zur Magnitudensättigung und zu Revisionen großer Beben | Vergleichen frühe und endgültige Lösungen für Einzelfälle oder Zeiträume. | Querschnitt, keine tägliche, öffentliche Folge aller Klassen; das AUDIT sucht sie und nennt sie mit Link. |
| Web-Archive | Gelegentliche Abzüge einzelner Ereignisseiten. | Unregelmäßig, nicht systematisch. |

Ob jemand die erste Zahl aller Beben täglich und öffentlich festhält, ist heute nicht geprüft und die erste Frage des
AUDIT an die Nachbarschaft.

## 6. Vorprüfung (ein Abruf je Frage, ein generischer Agent)

| Host | Abruf | Bedeutung für V0 |
|---|---|---|
| `earthquake.usgs.gov` | `robots.txt` **404**; `/fdsnws/event/1/count` ohne Parameter **200** (Zahl, 5 B); Feed-Datei 200, 24 514 B | Keine Sperre erklärt; Lizenz, Rate und Nutzungsbedingungen **nicht gelesen**. |
| `www.seismicportal.eu` | `robots.txt` 200, Ereignisabfragen gesperrt | **Gesperrt**; Frage an den Maintainer nur, wenn das AUDIT ihn braucht. |
| `www.emsc-csem.org` | `robots.txt` 200, nur Bild- und Doc-Pfade | Keine Sperre der Seiten gesehen. |

Weitere Abrufe zur Auswahl der Frage: `pypi.org/robots.txt` (sperrt die JSON-Pfade — ein anderer Kandidat, der damit
heute nicht trägt) und `services.swpc.noaa.gov/robots.txt` (404, nur Status). Zusammen sieben Abrufe; **disclosed:** der
Feed wurde vollständig geladen und kurz gelesen (34 Einträge, Feldnamen, Zähler der Statuswerte), nichts davon im
Repository gehalten; ein Abruf des Zählers der Ereignisschnittstelle ging an einen Pfad, dessen Bedingungen der Pass
noch nicht gelesen hatte — das AUDIT weiß es besser, nichts weiter gesendet.

## 7. Grenzen, ehrlich

- **Keine Anschuldigung (E-2).** Eine Revision ist der Zweck des Verfahrens, kein Fehler; ausgegeben werden Verteilungen
  je Klasse und Katalog, nie ein einzelnes Beben als „falsch".
- **Keine Personen (I8).** Betreuer- und Kontaktfelder werden nicht gelesen.
- **Keine Warnung, keine Vorhersage.** Das Instrument misst die Zahl eines Katalogs, es warnt niemanden und sagt nichts
  über künftige Beben.
- **Nähe zu Planetary Listening.** Dasselbe Fachgebiet, eine andere Frage (veröffentlichte Zahl, nicht Wellenform); keine
  Daten oder Schwellen werden geteilt.
- **Möglicherweise kein Kandidat.** Trägt die Detailansicht die früheren Lösungen mit Zahl, bleibt kein Tageslicht; dann
  endet das AUDIT mit No-Go, und das ist ein Ergebnis.

## 8. Nächster Schritt

AUDIT, ohne Tor, in einer Nacht, in der kein früherer Kandidat einen Schritt fällig hat: (1) Nutzungsbedingungen und
Lizenz der Quelle lesen, bevor etwas weiteres abgerufen wird; (2) die Detailansicht von zwei Beben (einem
`automatic`, einem `reviewed`) lesen — tragen die Produktversionen die frühere Zahl?; (3) Größe und Takt der Feeds;
(4) Nachbarn mit Link belegen; (5) die Schnittstelle der Schwesterseite nur lesen, wenn sie nicht gesperrt ist. Ein Abruf
je Frage, Proben mit Manifest unter `firstmagnitude/probes/<Datum>/`. Das Tor für V0 bleibt das GO des Maintainers.
