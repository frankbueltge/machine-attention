# The Catalogue's Memory — AUDIT, Teil 1

**Datum:** 2026-12-01 · **Stufe:** AUDIT (Teil 1) · **Exposé:** `docs/2026-11-30-kandidat-the-catalogue-memory.md` ·
**Proben:** `cataloguememory/probes/2026-12-01/manifest.json` (34 Abrufe, je Adresse ein Versuch, 07:38–07:47 UTC; dazu 4
nicht konservierte Vorab-Abrufe, §7). `verify.py` hält `cataloguememory/probes/` ab heute wie die Proben der anderen
Kandidaten (`check_snapshots`, beide Richtungen).

**Anlass.** Alle früheren Kandidaten mit einem nächsten Schritt warten auf ein Tor des Maintainers
(`REQUESTS.md`); das Exposé nennt dieses AUDIT als nächsten Schritt, ohne Tor.

**Kurzfassung.** Vier der fünf Kataloge des Exposés sind für V0 nicht lesbar — drei durch die eigenen Regeln der
Betreiber, einer durch einen Verbindungsabbruch. Der fünfte, der US-Katalog, ist **nicht mehr die Software, die das
Exposé annahm**: er ist neu gebaut, hat eine offene, dokumentierte Schnittstelle, trägt je Eintrag einen
Ernteeintrag mit Hash und liefert **keine Eintragsgeschichte**. Das Tageslicht bleibt für ihn offen und ist
schmaler als im Exposé: nicht „was stand dort", sondern „was wurde wann neu geerntet, und was davon änderte sich".

## 1. Die Nachbarschaft — zuerst, wie das Exposé §5 es verlangt

| Nachbar | Beleg | Befund |
|---|---|---|
| **Data.gov Archive** der Library Innovation Lab, Harvard Law School | `neighbours/lil-source-coop-excerpt.txt` | Spiegel aller Dateien von Data.gov, **zwischen 2024-11-19 und 2025-02-06** gesichert; je Datensatz `<name>/<version>.zip` und `metadata/<name>/<version>.json`, `<version>` = Zahl der eigenen Abzüge. Ein Fenster von rund 11 Wochen, kein Tagesablauf, **seit 2025-02 nicht fortgesetzt** (Seite: Last Updated 2026-07-06 — ein Verwaltungsstand, keine neuen Abzüge belegt). Es sichert die Datei samt Metadaten **zum Abzug**, nicht die Geschichte des Eintrags. |
| **Wayback Machine** | `neighbours/wayback-available.json` | Der Eintrag `catalog.data.gov/dataset/electric-vehicle-population-data` hat einen Abzug vom 2026-11-30 — gelegentliche Abzüge einzelner Seiten, kein Tagesabzug aller 534 606 Einträge. Mehr als diese eine Stichprobe wurde nicht gefragt. |
| **Aktivitätsliste der Katalogsoftware** (Exposé §5, erster Nachbar) | `openapi.json`, `uk/…` | **Entfällt für den US-Katalog**: die neue Schnittstelle kennt keine Aktivitätsliste (21 Pfade, keiner dafür). Beim UK-Katalog antworteten Statusabruf und Aktivitätsliste mit 403 und der Host sperrt Roboter (§2) — nicht beurteilbar. |
| Einmalige Linkfäule-Studien | — | **Nicht gesucht** in dieser Nacht (kein Abruf ohne Charta-Grund); bleibt offen für Teil 2, gehört aber nur zur Einordnung. |

Der Nachbar, der Tageslicht nehmen könnte, existiert für 2024-11 bis 2025-02 und endet dort. Wer heute fragt, was
im Dezember 2025 im US-Katalog stand, findet es nur, wenn jemand damals gelesen hat.

## 2. Je Katalog

| Katalog | Endpunkt | Status | `robots.txt` | Lizenz der Metadaten | Charta |
|---|---|---|---|---|---|
| **USA** | `catalog.data.gov/api/v1/…` (OpenAPI 3.1 unter `/openapi.json`, 19 728 B) | 200 | `User-agent: *` nur `Crawl-Delay: 10` (`us/robots.txt`); eingehalten, kleinster Abstand zweier Abrufe 11 s | je Eintrag im Feld `license` des Datensatzes (Beispiel: ODbL 1.0 des Herausgebers); für den Katalog selbst **nicht gelesen** | **innerhalb** |
| **Vereinigtes Königreich** | `ckan.publishing.service.gov.uk` (Umleitung von `www.data.gov.uk/api/…`, 301) | 200 (Zählabfrage), 403 (Status, Aktivität) | **`User-agent: *` → `Disallow: /`** (`uk/robots.txt`) | nicht gelesen | **außerhalb** (§3) |
| **Frankreich** | `www.data.gouv.fr/api/1/site/` | 200 (2 482 B); `/api/1/datasets/`, `/api/2/datasets/`, `/robots.txt` **keine Antwort**: Verbindung zurückgesetzt | nicht lesbar | nicht gelesen | `/api/1/site/` innerhalb, Rest **nicht erreichbar von diesem Container** |
| **EU-Aggregator** | `data.europa.eu/api/hub/search/…` | 200 (Zählabfrage) | **`/api/hub/search/*` und `/api/hub/repo/*` sind für `User-agent: *` gesperrt** (`eu/robots.txt`, Zeilen 73–74) | nicht gelesen | **außerhalb** (§3) |
| Deutschland | `www.govdata.de` | — | `Disallow: /` (Exposé §6) | — | außerhalb; nicht abgerufen |

## 3. Zwei Sperren, die das Exposé nicht sah

- **UK.** Das Exposé las die `robots.txt` von `www.data.gov.uk` (sperrt `/v1`, `/search/`, nicht `/api/`). Die
  Schnittstelle liegt heute auf einem anderen Host, `ckan.publishing.service.gov.uk`, dessen `robots.txt` **jeden Agenten
  vollständig sperrt**. Drei Abrufe an diesen Host gingen hinaus, **bevor** die Datei gelesen war (sie kam im selben Stapel zuerst an, gelesen wurde sie danach) (Zählabfrage, Status,
  Aktivität; Antworten 200, 403, 403); sie sind nur als Hash gehalten, ohne Bytes, und an diesen Host geht nichts mehr.
  Das Muster ist dasselbe wie bei OSCAR, den E-utilities und `www.dwd.de`: die Vorprüfung des Exposés galt der
  Adresse, die der Leser nennt, nicht der, auf die sie weiterleitet.
- **EU.** Das Exposé sah „im Auszug keine Sperre der Schnittstellen". Die vollständige Datei sperrt
  `/api/hub/search/*`. Zwei Zählabfragen (der Vorab-Abruf und ein zweiter) gingen **vor** dem Lesen der Datei hinaus;
  die Antwort (2 041 262 Einträge) wurde gelesen, ihre Bytes sind nicht konserviert, und an diesen Pfad geht nichts mehr.

Beides gehört dem Maintainer, nicht diesem Lauf (`REQUESTS.md`, 2026-12-01).

## 4. Der US-Katalog — die Schnittstelle, wie sie ist

Der Katalog (`Datagov Catalog`, Version 0.1.0 laut OpenAPI) ist nicht CKAN: die Pfade des Exposés
(`/api/3/action/…`, `/api/action/…`) antworten 404, und die Software hat andere Verben. Gelesen, mit den Proben als Beleg:

- **Umfang.** `/api/v1/stats`: **534 606** Einträge, davon 184 144 mit `isPartOf` (`us/stats.json`).
- **Liste.** `/api/v1/search` mit `per_page` bis **1000** (Obergrenze laut OpenAPI), Durchlauf mit `after` (ein
  Such-nach-Marke, keine Seitenzahl), Sortierung `last_harvested_date` **neueste zuerst** (der Parameter `order` hatte in
  zwei Abrufen keine erkennbare Wirkung — nicht bewiesen). Ein Eintrag der Liste wiegt rund **6,5 kB** (100 Einträge:
  652 292 B; 1000: 5 939 913 B, beide laut Header, die Antworten wurden auf 600 000 B gekappt gelesen). Ein
  **Vollabzug wäre rund 3,5 GB je Tag** — für V0 nicht tragbar; das Zeit-Sortierte führt zu einem Delta (§6).
- **Der Ernteeintrag.** Jeder Eintrag trägt `harvest_record` (Adresse) und `last_harvested_date`. Der Ernteeintrag
  (`/api/v1/harvest_record/<id>`, 2 764 B) liefert `action` (im Beispiel `update`), `status`, `date_created`,
  `date_finished`, `source_hash`, `harvest_job_id`, `harvest_source_id`, `identifier` und die rohe Quelle
  (`source_raw`, dort stehen Kontaktfelder; **nicht konserviert**, nur Schlüsselnamen, I8). **Es ist der jetzige Stand,
  keine Folge von Ständen**: ein Eintrag je Datensatz, kein Verweis auf einen früheren.
- **Fehlender Eintrag.** `/api/v1/dataset/<unbekannter Slug>` → 404 mit leerer Ergebnisliste (65 B). Ob ein
  **gelöschter** Eintrag dort anders antwortet als ein nie vorhandener, ist **nicht geprüft** — ohne bekannten
  gelöschten Eintrag keine Probe möglich; der Ernteeintrag kennt `action`, ob er dort `delete` zeigt, ist offen.
- **Metadaten-Lizenz.** Nur je Eintrag (Feld `license`); eine Lizenz des Katalogs für seine eigenen Metadaten wurde
  nicht gefunden und nicht gesucht.

## 5. Was daraus für die Frage folgt

Das Exposé fragte (a) Verschwinden, (b) stilles Umschreiben, (c) leere Uhr, (d) was der Katalog selbst behält.
Der Befund zu (d) für die USA lautet: **der Katalog behält den jetzigen Stand und seinen letzten Ernte-Hash, keine
Geschichte**. Das heißt: (b) und (c) sind mit `source_hash` und `modified` je Eintrag **zählbar, sobald die Lesung
läuft** — ein Eintrag, dessen `source_hash` wechselt, während `modified` stehen bleibt, ist ein stilles Umschreiben;
einer, dessen `last_harvested_date` vorrückt und dessen `source_hash` bleibt, ist eine leere Uhr der Ernte. (a) braucht
den Vergleich zweier Listen oder eine Löschkennung, die der Katalog (noch) nicht zeigt. Rückwirkend ist nichts zu holen,
außer dem, was das LIL-Archiv für 2024-11 bis 2025-02 hält (Dateien, nicht Eintragsgeschichte).

## 6. Empfehlung

**Bedingtes GO für ein schmales V0 allein auf dem US-Katalog**, gebunden an zwei Bedingungen, die Teil 2 prüft, und an
ein GO des Maintainers:

1. **Delta statt Vollabzug.** Sortierung `last_harvested_date`, nur Einträge, die seit der letzten Lesung neu geerntet
   wurden, abgeleitete Zeilen (`slug`-Hash, `source_hash`, `modified`, `license`, Anzahl der Ressourcen, nie Titel,
   Kontaktfelder oder Adressen). Teil 2 misst, **wie viele Einträge ein Tag neu erntet** (eine Seite zu 1000, ≈ 6 MB).
2. **Verschwinden.** Ohne Vollabzug sieht das Delta keine Löschung. Teil 2 prüft, ob die Anzahl (`/api/v1/stats`)
   gegen die Delta-Zählung ein Verschwinden bis auf Näherung erkennen lässt, ob die Liste der Organisationen mit
   Zählung (`/api/v1/organizations`, 21 851 B, im Beleg) als grober Tageszähler taugt — ein Verschwinden je Organisation
   wäre sichtbar, nicht je Eintrag.

Die Frage verengt sich also: nicht **Katalog × Eintrag × Tag**, sondern **Organisation × Tag** (Zählung) und
**Ernte-Delta × Tag** (Hash). Ein Takt von 10 s Abstand je Abruf hält eine Seite zu 1000 in unter einer Minute.

**Ehrlich, was nicht belegt ist:** ob ein Löschen sichtbar wird; ob `last_harvested_date` die Ernte oder den Inhalt
bewegt; ob die Software stabil bleibt (Version 0.1.0, Pfade wechselten seit dem Exposé schon einmal vollständig).

## 7. Offengelegt

- Vier Vorab-Abrufe vor der Probe, **nicht konserviert**: `catalog.data.gov/api/3/action/package_search?rows=0`
  und `…/api/action/…` (404, 404), `data.gov.uk/api/action/package_search?rows=0` (301), `data.europa.eu/api/hub/search/search?limit=0`
  (200, 41 B). Der letzte ist der erste der beiden EU-Abrufe von §3.
- Die französische `/api/1/datasets/` wurde dreimal gefragt (in drei Stapeln), jedes Mal ohne Antwort; die Regel „ein
  Versuch je Adresse" wurde hier **gebrochen** — der Abbruch sah nach einem Pfadfehler aus; belegt ist das nicht,
  eher ein Filter des Betreibers; an diesen Host geht nichts mehr, bevor der Maintainer entschieden hat.
- Ein Ernteeintrag wurde erst mit falscher Kennung (der ganzen Adresse) gefragt (404, 36 B, konserviert).
- Der Abzug `us-search-lastharvested` bat `order=asc`; die Antwort entsprach der ohne `order` — kein Beleg für die
  Wirkung des Parameters.
- Kontaktfelder: kein Eintrag wurde mit Kontaktfeldern konserviert (Ableitung per Erlaubnisliste, im Manifest je
  Eintrag als `derivation`); Titel stehen nur als Hash, der Herausgeber nur als Host.
- `source.coop` wurde als Seite gelesen (268 902 B), nur ein Textauszug von 1 501 B ist konserviert.

## 8. Nächster Schritt

AUDIT Teil 2 (kein Tor, in einer Nacht ohne früheren Schritt): die Tagesernte messen (eine Seite zu 1000 nach
`last_harvested_date`, ein Abruf), die Aufzählung der Organisationen als Tageszähler prüfen (zwei Abrufe im Abstand
einiger Stunden sind nur aus zwei Läufen möglich — also zwei Nächte), und ob `/api/v1/harvest_record/<id>/raw` eine
Löschkennung zeigt (einen Eintrag, der in der Liste fehlt, gibt es heute nicht). Dann die Anfrage nach dem GO.
Vorher: nichts an den Hosts UK, EU, FR.
