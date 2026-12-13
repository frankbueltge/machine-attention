# The First Magnitude — AUDIT, Teil 1

**Datum:** 2026-12-13 · **Stufe:** AUDIT (Teil 1 von mindestens 2) · **Vorgänger:** `docs/2026-12-12-kandidat-the-first-magnitude.md` §8
· **Proben:** `firstmagnitude/probes/2026-12-13/` (acht Abrufe, je einer, kein Retry; Manifest dort; `verify.py` hält sie wie die
übrigen Proben-Familien).

## 1. Bedingungen und Lizenz (Schritt 1 des Exposés, vor allem weiteren)

| Abruf | Status | Bytes | Befund |
|---|---|---|---|
| `www.usgs.gov/information-policies-and-instructions/copyrights-and-credits` | 200 | 88 994 | „USGS-authored or produced data and information are considered to be in the U.S. Public Domain“; nicht jede Abbildung/Foto der Seiten ist es — wir lesen nur Daten, keine Bilder. Quellenangabe ist erbeten, nicht Bedingung. |
| `earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php` (Feed-Doku) | 200 | 12 984 | Feeds „updated every minute“; Felder `mag`, `magType`, `status`, `updated`, `ids`, `sources`, `types`. |
| `earthquake.usgs.gov/fdsnws/event/1/` (Schnittstellen-Doku) | 200 | 36 735 | Parameter `includesuperseded`, `includedeleted`, `updatedafter`, `reviewstatus`; Obergrenze 20 000 Ereignisse je Abfrage (sonst 400); Zeit-/Flächengrenzen „evaluated, not enforced“. Eine Rate-Angabe steht dort nicht; `robots.txt` des Hosts: 404 (Exposé §6). |

Charter: öffentlich, ohne Login, ohne Kosten, keine Personendaten — **innerhalb**. Die Schnittstelle erklärt keine Sperre und keinen
Schlüsselzwang. Nicht gelesen: Betreuer-/Kontaktfelder (I8).

## 2. Die erste Frage: trägt die Detailansicht die frühere Zahl? — Teilweise, und das ändert den Zuschnitt

Zwei Beben, beide am 2026-12-12 geschehen und beim Abruf 2026-12-13 im 2,5-Tage-Feed (61 Einträge, 43 278 B — das Exposé sah gestern 34).

1. **`status: reviewed`, `us7000u5ti`** (2,9 ml). Detailansicht und Schnittstelle mit `includesuperseded=true` liefern **dieselben
   zwei Produkte** (`origin`, `phase-data`, ein Beitragender): **keine frühere Zahl**. Der Katalog führt hier nur den Stand.
2. **`status: automatic`, `nc75477451`** (2,9 ml). Die Detailansicht trägt je Beitragendem **nur dessen jetzigen Stand** — drei
   gleichzeitige Ursprünge verschiedener Netze (nc 2,90 `automatic`; us 2,9 `reviewed`; nn 2,99 `reviewed`). Mit
   `includesuperseded=true` kommt zusätzlich **eine überholte Lösung desselben Beitragenden**: nn 2,97 `automatic`
   (`updateTime` 1797112258488), später durch nn 2,99 `reviewed` abgelöst. Dateien: `detail-automatic-nc75477451.geojson`,
   `fdsn-superseded-nc75477451.geojson`.

**Was daraus folgt.** Die Antwort auf „kein Tageslicht, No-Go“ ist **nein, aber enger**: Der Katalog hält die überholten Lösungen
**je Beitragendem und je Produkt** mit Zahl und Zeitstempel — das ist ein Teil von (a)–(c) für Beben, die er noch so führt. Nicht
belegt ist:
- ob die überholten Lösungen **dauerhaft** bleiben (Probe an einem Beben von vor Monaten/Jahren: Teil 2);
- ob die **bevorzugte** Zahl zu einem Zeitpunkt — die, die Feed und Presse zeigten — aus der Historie rekonstruierbar ist (die
  Auswahlregel zwischen Beitragenden ist nicht Teil der Ausgabe); der Feed zeigt nur den jeweiligen Stand;
- was bei **gelöschten** Beben bleibt (`includedeleted`, sonst 409 laut Doku) — (d) des Exposés;
- ob `magType`-Wechsel (e) in den überholten Produkten stehen (hier: in beiden Fällen `ml` durchgehend, kein Beleg).

Das Tageslicht, das bleibt: die **veröffentlichte, bevorzugte** Zahl im Takt des Feeds (Minuten), ihre Setzzeit und das
Verschwinden — nicht die Zahl eines einzelnen Beitragenden. Das ist enger als das Exposé und muss im Exposé-Satz stehen: die
Messung heißt „was der Feed zu einer Uhrzeit zeigte“, nicht „was der Katalog je gehabt hat“.

## 3. Größe und Takt (Schritt 3, vorläufig)

- Feed `2.5_day`: 43 278 B bei 61 Einträgen ≈ 710 B je Eintrag; ein Tagesabzug aller M2,5+ des Feeds reicht in der Größenordnung
  von 40–50 kB, abgeleitet gespeichert (Exposé §4: Hash der Kennung, Klasse, `mag`, `magType`, `status`, `updated`) deutlich darunter.
- Takt: der Feed wird „jede Minute“ erneuert; ob eine tägliche Lesung Setzzeiten von Stunden auflöst, hängt an der **Revisionsrate**
  und ist nicht beantwortet. Beobachtung dieser Probe: beim `automatic`-Beben lagen die Beitrags-`updateTime`s innerhalb ≈ 1 h
  nach dem Ereignis (Spanne 1797112258488 → 1797114891040 ms ≈ 44 min) — eine **Stichprobe von eins**, kein Befund.
- Ausstehend: zwei Lesungen im Abstand von Stunden desselben Feeds, um zu sehen, welcher Anteil der `automatic`-Einträge sich ändert.

## 4. Nachbarn (Schritt 4) — offen

Heute **nicht** belegt; die Nachbarn bleiben die des Exposés §5 und sind „aus dem Gedächtnis“ genannt. Teil 2 sucht und verlinkt
sie (Magnituden-Revisions-Literatur; ein Archiv der Feed-Abzüge; die Europa-Seite), oder streicht sie.

## 5. Europa (Schritt 5)

Nicht angefasst: die Ereignisschnittstelle des europäischen Portals ist laut seiner `robots.txt` gesperrt (Exposé §6), und die
Schwesterseite wurde heute nicht abgefragt. Europa bleibt Teil 2 oder entfällt; **die Frage kann auf eine Seite zugeschnitten
werden**, wie bei The Catalogue's Memory.

## 6. Empfehlung (vorläufig, Teil 1)

**Weiter zu Teil 2, kein No-Go.** Zuschnitt: nur der US-Katalog; Messgröße = die im Feed bevorzugte Zahl je Lesung, ergänzt um
die überholten Lösungen aus der Schnittstelle als **Gegenprobe**, nicht als Quelle. Teil 2 prüft: Dauer der überholten Produkte an
alten Beben, Verhalten bei gelöschten Beben, zwei Feed-Lesungen im Abstand, die Nachbarn mit Link. **Das Tor für V0 bleibt das GO
des Maintainers**; ein Eintrag in `REQUESTS.md` folgt erst, wenn der Audit abgeschlossen ist.

## 7. Offengelegt

Acht Abrufe, alle nach dem Lesen der Bedingungen (Reihenfolge Abruf 1–3 Bedingungen, danach Daten); keine Ortsangaben, Texte oder
Personenfelder im Repository **außer** den Probendateien selbst, die Kennungen und `place`-Zeichenketten des Feeds enthalten —
öffentliche Katalogdaten, aber keine abgeleiteten Reihen; für V0 würde nur gelten, was das Exposé §4 vorsieht. Keine Anschuldigung
(E-2): Revision ist der Zweck des Verfahrens.
