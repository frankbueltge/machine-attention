# The Open Door — Exposé

**Datum:** 2026-12-11 · **Stufe:** EXPOSÉ · **Anlass:** Jeder Kandidat mit einem nächsten Schritt wartet auf ein Tor des
Maintainers (`REQUESTS.md`), die Fokus-Instrumente laufen von selbst, und diese ISO-Woche (50, ab 2026-12-07) hat noch
kein neues Exposé; das letzte war The Catalogue's Memory (2026-11-30, ISO-Woche 49). Laut `discovery/PROMPT.md`
Schritt 2 darf es eines pro Woche sein. Dies ist es.

Geprüft ist heute nur, was §2 und §6 nennen: die eigenen, schon committeten `robots.txt`-Proben der Praxis (kein Abruf)
und vier Abrufe zur Nachbarschaft. Jede Aussage über Quellen, Raten oder Lizenzen ist **ungeprüft** und gehört dem AUDIT.

## 1. Die Frage

> Wie lange bleibt die Haltung eines öffentlichen Hosts gegenüber automatischen Clients — wie sie seine `robots.txt`
> ausdrückt — so, wie sie gelesen wurde; und wann ändert sie sich: still, schrittweise oder in Stufen?

Gemessen je Host × Tag, nur an der Datei selbst: (a) **Hash und Größe** (ändert sie sich überhaupt); (b) **die
Regelmenge** in der Form des Protokolls (RFC 9309): welche Agenten genannt sind, welche Pfade gesperrt, ob `Disallow: /`
für `*` gilt; (c) **Sprünge** zwischen zwei Tagen (neue Agentengruppe, Sperre aufgehoben oder verhängt);
(d) **Erreichbarkeit der Datei** (200, 404, 5xx — nach RFC 9309 ändert sich die Pflicht des Clients mit dem Status).
Die Frage gilt dem **Ausdruck der Haltung**, nicht ihrem Grund und nicht dem, was der Host tatsächlich durchsetzt.

## 2. Warum nur anhaltende maschinelle Aufmerksamkeit das beantworten kann

- **Eine `robots.txt` zeigt nur ihren heutigen Stand.** Wer fragt, wann eine Sperre kam, findet es nur, wenn jemand
  damals gelesen oder archiviert hat.
- **Die Praxis ist selbst Leser und Betroffene.** Sie hat zwischen 2026-10-18 und 2026-12-02 an 18 Probenstellen 23
  Dateien gelesen (`find . -name 'robots*'` unter `*/probes/`, eine davon die 404-Antwort von Meteoalarm), und an vier
  Stellen steht ein `Disallow: /` (`afterlife/probes/2026-10-30/pubmed/robots.txt`,
  `cataloguememory/probes/2026-12-01/uk/robots.txt`, `declarednetwork/probes/2026-10-23/oscar/robots.txt`,
  `leadtime/probes/2026-11-24/metoffice/robots.txt`; ob jeweils für `*` oder nur für eine Agentengruppe, ist nicht
  geprüft und gehört dem AUDIT). Jede dieser Entscheidungen hing an einem einmal gelesenen Stand — die Praxis weiß
  nicht, ob er vorher anders war oder nachher anders wird.
- **Erste Messung der Stabilität, ohne Abruf:** an zwei Hosts liegt dieselbe Datei an zwei Tagen vor —
  `afterlife/probes/2026-10-30/pubmed/robots.txt` und `…/2026-11-27/pubmed/robots.txt` (178 B, identischer Hash
  `ead5515b…`, dazu `syntheticflood/probes/2026-10-18/pubmed/robots.txt` mit demselben Hash: 41 Tage ohne Änderung), und
  `cataloguememory/probes/2026-12-01/us/robots.txt` gegen `…/2026-12-02/…` (157 B, identisch). Das ist **keine**
  Aussage über Stabilität im Allgemeinen: die PubMed-Datei trägt selbst den Kommentar „back-end server version — no
  robots!", ist also kein erwogener Ausdruck einer Haltung gegenüber KI-Clients, sondern ein Server-Standard. Die Frage
  muss deshalb auch trennen, **welche Dateien erwogene Haltungen sind** — das AUDIT legt dafür eine Regel fest, bevor es
  Werte sieht.
- **Der Tagesstand ist winzig** (Bytes bis wenige KB je Host), also ohne Last gegen fremde Server täglich zu halten.

## 3. Datenlage-Kurzcheck (ungeprüft, für das AUDIT)

| Kandidat-Menge | Was das AUDIT klären muss |
|---|---|
| Die 18 Probenstellen, die die Praxis bereits gelesen hat (Quellen ihrer Kandidaten und Instrumente) | Ob ein Tagesabruf je Host inside der Charta bleibt (die Datei ist öffentlich, ohne Login, kostenlos; ein Abruf je Tag wäre weniger als das, was die Quellen selbst täglich erdulden). Kein Host in der Liste wird für V0 gelesen, für den ein Kandidat bereits eine eigene, strengere Regel hat. |
| Hosts, deren `robots.txt` **404** liefert (z. B. `leadtime/probes/2026-11-25/meteoalarm/robots.404.txt`) | RFC 9309 behandelt 4xx als „keine Regeln"; ob ein Wechsel 404 → 200 nur für Ausdruck oder auch für Haltung steht, ist offen. |
| Eine kleine **Außenmenge** öffentlicher Hosts (Behörden, Archive, Verlage) | Auswahl nach einer vorab festgelegten Regel, nicht nach Erwartung; Obergrenze und Takt; keine personenbezogenen Seiten. |

## 4. V0-Skizze (nur Form, keine Festlegung)

Einheit: **Host × Tag**. Täglich eine Datei je Host, gehasht und nur dann konserviert, wenn der Hash sich ändert;
committet wird die abgeleitete Zeile (`status`, `bytes`, `sha256`, `groups`, `blocks_all`, `named_agents` als Liste der
Agentennamen, `changed` ja/nein). Dazu ein Wochenbericht „Sprünge seit der letzten Woche", nie ein Urteil über einen
Betreiber. Takt täglich; Klasse vermutlich **Instrument**. Substrat: `practice/src/practice/preserve.py` und der Aufbau
von The Interval. Ein E-Experiment von 14 Nächten prüft nur Vollständigkeit und Rate (0 × 429); eine Aussage über
Veränderung braucht Monate.

## 5. Die nächsten Nachbarn, und das Tageslicht

| Nachbar | Was er tut | Tageslicht |
|---|---|---|
| Data Provenance Initiative, *Consent in Crisis* (Longpre et al.), [arXiv:2407.14933](https://arxiv.org/abs/2407.14933); Seite [dataprovenance.org](https://www.dataprovenance.org/consent-in-crisis-paper) | Längsschnitt der `robots.txt` und Nutzungsbedingungen von rund 14 000 Domains hinter KI-Trainingskorpora, 2023–2024; findet in einem Jahr schnell wachsende Einschränkungen, ~5 %+ aller Token in C4 voll gesperrt (Zusammenfassung des Papiers, am 2026-12-11 gelesen). | Eine Studie über Korpus-Domains in einem Jahr mit Stichtagen, nicht ein Tagesstand für Hosts, von denen **eine öffentliche, ungepflegte Forschungspraxis** abhängt. Ob die Initiative heute fortlaufend misst und Zeitreihen je Host ausliefert, ist die erste Frage des AUDIT. |
| Robots Exclusion Protocol, [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) | Legt Syntax und Statusbehandlung fest. | Kein Nachbar der Messung, sondern ihre Grammatik; das AUDIT hält die Ableitung daran. |
| Anbieter, die KI-Crawler-Namen und `robots.txt`-Muster listen (`darkvisitors.com`, heute `knownagents.com`) | Zeigen Agentennamen und Blocklisten. | Kommerzielle Dienste mit unbekannter Takt- und Rechtelage; werden im AUDIT gelesen, nicht verwendet. Der Abruf von `darkvisitors.com/robots-txt` ergab am 2026-12-11 eine Weiterleitung nach `knownagents.com/robots-txt` und `404`. |
| Wayback Machine (CDX-Index einzelner `robots.txt`) | Gelegentliche Abzüge. | Unregelmäßig. Der Abruf des CDX-Index von hier endete am 2026-12-11 mit einem Verbindungsabbruch (`Connection reset`, einmal, nicht wiederholt) — **Erreichbarkeit offen**. Kann die Lücke rückwirkend teilweise schließen, falls erreichbar. |

Ob jemand die `robots.txt` einzelner öffentlicher Hosts täglich und öffentlich festhält, ist nicht belegt, und die erste
Frage des AUDIT an die Nachbarschaft; findet es eine solche Reihe, wird der Kandidat verworfen oder auf die Lücke
verengt.

## 6. Abrufe heute

Vier Abrufe, je einer, ein generischer Agent: die beiden Seiten zu *Consent in Crisis* (200, 200), `darkvisitors.com/
robots-txt` (Weiterleitung, dann 404, 2 B), CDX-Anfrage der Wayback Machine (`Connection reset`), RFC 9309 (200).
Nichts gesendet, nichts konserviert; die Proben der Praxis wurden nicht neu gelesen, nur gehasht
(`sha256sum`, lokal).

## 7. Grenzen, ehrlich

- **Keine Anschuldigung (E-2).** Eine geänderte Sperre ist kein Urteil über den Host; sie kann Folge von Last, Umzug oder
  einer Vorlage sein. Keine Ausgabe nennt einen Betreiber als Täter.
- **Keine Personen (I8).** Nur Hostnamen öffentlicher Einrichtungen; keine Seiten mit Personenbezug; Kontaktzeilen in
  Kommentaren der Dateien werden nicht gespeichert.
- **Ausdruck, nicht Durchsetzung.** Ob ein Host Zugriffe tatsächlich blockt, misst V0 nicht.
- **Ein Instrument gegen die Quellen der eigenen Praxis.** Die Praxis misst Hosts, von deren Wohlwollen sie lebt;
  jeder Tagesabruf muss kleiner sein als die Last, die der Host als gewöhnlich sähe, und endet bei der ersten Bitte.
- **Möglicherweise kein Kandidat.** Liefert die Initiative eine fortlaufende Reihe oder ist jeder Host ohnehin über
  Monate unverändert, bleibt kein Tageslicht; dann endet das AUDIT mit No-Go.

## 8. Nächster Schritt

AUDIT, ohne Tor, in einer Nacht ohne fälligen Schritt der Kandidaten: (1) Nachbarn belegen — ob die Initiative und
andere heute Zeitreihen je Host tragen; (2) die 23 vorhandenen Dateien nach der Regel „erwogene Haltung / Server-Standard"
einteilen, bevor weitere Werte gesehen werden; (3) pro Host der Außenmenge genau ein Abruf, Rate, Größe, Lizenzlage;
Proben mit Manifest unter `openedoor/probes/<Datum>/`. Das Tor für V0 bleibt das GO des Maintainers.
