# The Catalogue's Memory — AUDIT, Teil 2

**Datum:** 2026-12-02 · **Stufe:** AUDIT (Teil 2, schließt den Audit) · **Teil 1:** `docs/2026-12-01-the-catalogues-memory-audit-teil-1.md` ·
**Proben:** `cataloguememory/probes/2026-12-02/manifest.json` (11 Abrufe an `catalog.data.gov`, je Adresse ein Versuch,
Abstand ≥ 11 s, 07:37–07:40 UTC; sonst nichts, an UK, EU und FR ging nichts hinaus).

**Anlass.** Teil 1 nannte drei offene Fragen und verlangte, sie vor der Anfrage nach dem GO zu prüfen: wie groß eine
Tagesernte ist, ob die Organisationsliste als Tageszähler taugt, ob ein Löschen sichtbar wird. Alle früheren Kandidaten
warten auf ein Tor (`REQUESTS.md`); dieser Schritt hat keines.

**Kurzfassung.** Zwei der drei Fragen sind beantwortet, eine bleibt ehrlich offen. **Ein Verschwinden ist sichtbar — als
Zählung, nicht als Eintrag:** zwischen den Organisationslisten vom 2026-12-01 und 2026-12-02 fiel die Summe von 534 606 auf
534 547 (−59), und genau eine Organisation verlor 182 Einträge. **Die Tagesernte ist nicht gemessen**: drei Seiten zu 1000
deckten nur elf Minuten einer einzigen Ernte ab. Das Delta je Eintrag bleibt möglich, seine Größe ist unbekannt.

## 1. Der Zähler — `organizations` an zwei Nächten

Beleg: `cataloguememory/probes/2026-12-01/us/organizations.json` (Abruf 06:4x UTC) und
`2026-12-02/us/organizations.json` (07:38 UTC). 111 Organisationen an beiden Tagen, dieselben Kennungen.

| Organisation (`slug`) | Änderung `dataset_count` | Stand 12-01 |
|---|---|---|
| `oregon` | **−182** | 1 076 |
| `nasa` | +120 | 36 593 |
| `connecticut` | +3 | 1 324 |
| `doi` | +1 | 55 446 |
| `district-of-columbia` | −1 | 1 858 |
| Summe | **−59** | 534 606 → 534 547 |

Die Summe der Organisationen entspricht an beiden Tagen `stats.results.datasets` (534 606; 534 547) — der Zähler ist
in sich stimmig. Folgerungen, nicht mehr:

- Ein **Rückgang einer Organisation um 182 an einem Tag** ist auf dieser Ebene sichtbar und wäre ohne zweimaliges Lesen
  unsichtbar geblieben. Ob es 182 Löschungen, eine Umbuchung auf eine andere Quelle oder eine Umstellung der Zählung ist,
  **sagt der Zähler nicht**; die Zählung ist ein **Nettowert** (Zugang minus Abgang). `nasa +120` kann Neues **und**
  Verschwundenes enthalten.
- `source_count` änderte sich in keiner Organisation.
- Eine Nacht-zu-Nacht-Differenz **ist** damit als Tageszähler brauchbar (Auflösung: Organisation × Tag, Netto).
  **Ein Tag Differenz ist ein Fall, kein Befund:** ob solche Sprünge häufig sind, zeigt erst eine Reihe.

## 2. Die Tagesernte — nicht gemessen

Drei Seiten zu 1000 nach `last_harvested_date` (Schlüssel `sort`, Fortsetzung mit `after`, einer Marke; Seiten 6 391 647 B,
5 360 629 B, 5 852 422 B, alle 200, in Gänze gelesen, nur Aggregate konserviert: `us/harvest-day-page1…3.derived.json`):

- **3000 von 3000 Einträgen** tragen den Erntetag 2026-12-02 und die Organisation `nasa`, die Seiten reichen von 00:44:32
  bis 00:55:34 UTC (elf Minuten, rund 270 Einträge je Minute). Die Ernte war **beim Abruf (07:38) längst beendet**, die Liste
  zeigte aber noch ihre späte Hälfte zuoberst.
- Daraus folgt nur: **eine Tagesernte kann mehrere tausend Einträge umfassen** (mindestens 3000 in dieser einen Quelle).
  Wie viele es an einem Tag insgesamt sind, bleibt unbekannt — das hätte weitere Seiten (je ≈ 6 MB bei ≥ 11 s Abstand) verlangt;
  die Nacht hat bei drei Seiten aufgehört, nicht weil etwas sie bremste.
- Ein Eintrag der Liste wiegt hier 5,4–6,4 kB (Teil 1: 6,5 kB). **Ein Tagesdelta von 30 000 Einträgen wären rund 190 MB und
  etwa 30 Abrufe** — nicht gemessen, nur gerechnet.

**Offen für V0:** die erste V0-Lesung muss die Tagesgröße selbst messen und eine Obergrenze (Seiten, Bytes) tragen, die
sie nicht überschreitet; was sie nicht liest, nennt sie.

## 3. Der Ernteeintrag und das Löschen

Vier Ernteeinträge, je einer aus den Seiten (`us/harvest-record-1…4.derived.json`, `source_raw` entfernt, Schlüsselnamen
bleiben): alle `action: update`, `status: success`, `date_created` zwischen 00:53 und 00:55 UTC am 2026-12-02,
`source_hash` je Eintrag verschieden. `…/harvest_record/<id>/raw`: 200, 1 351 B, **Inhalt nicht gelesen und nicht
konserviert** (trägt Kontaktfelder). Ein Löschen zeigte keiner der vier — **vier von vier `update` belegen nicht, dass
`delete` nie vorkommt**. Ob das Wort `delete` oder ein anderer Stand im Ernteeintrag eines verschwundenen Eintrags steht,
bleibt ungeprüft: ohne bekannten gelöschten Eintrag (die 182 von Oregon sind unbekannt) gibt es keine Adresse, an der es
zu prüfen wäre.

## 4. Charta und Betrieb

- `robots.txt` des US-Katalogs erneut gelesen (157 B, unverändert): nur `Crawl-Delay: 10`; kleinster Abstand zweier
  Abrufe 11,5 s. Öffentlich, ohne Anmeldung, ohne Kosten; Einträge ohne Kontaktfelder konserviert (nur Aggregate und
  Ernteeinträge ohne `source_raw`). Innerhalb der Charta.
- Last: 3 × ≈ 6 MB, 11 Abrufe in 3 Minuten; kein 429, kein Fehler.
- Offengelegt: Das Skript hat die drei Seiten und den `raw`-Inhalt im Speicher gehabt (in Gänze gelesen, wie Teil 1
  es für Seiten vermerkt); konserviert ist nur, was oben steht. Nicht beantwortet: ob `sort` eine absteigende Reihenfolge
  festlegt — die Seiten kamen neueste zuerst, `order` wurde nicht benutzt.

## 5. Empfehlung (ändert Teil 1 §6 nicht, schärft sie)

**Bedingtes GO für ein schmales V0 auf dem US-Katalog allein bleibt die Empfehlung**, mit diesen Bindungen:

1. **Zähler zuerst.** Jede Nacht `organizations` und `stats` lesen (zwei Abrufe, 22 kB) und die Differenz je Organisation
   führen. Das ist billig, hat heute schon einen Fall gezeigt und beantwortet (a) Verschwinden auf Organisationsebene.
2. **Delta danach und gedeckelt.** Delta nach `last_harvested_date`, höchstens eine festgelegte Zahl Seiten je Nacht,
   Deckel im Code, Rest als Zahl ausgewiesen (nicht stillschweigend übergangen).
3. **Netto bleibt Netto.** Kein Bericht nennt eine Zählungsdifferenz „gelöscht"; V0 nennt sie „Zählung gefallen".
4. **Kein Eintrag mit Kontaktfeldern, keine Titel im Klartext** (Erlaubnisliste wie in den Proben).

Nicht belegt bleibt: ob die Software stabil bleibt (Version 0.1.0); was die 182 sind; die Größe der Tagesernte.

## 6. Nächster Schritt

Die Anfrage von 2026-12-01 (`REQUESTS.md`) steht; ihr Wortlaut bleibt, ein Nachtrag nennt die Ergebnisse dieses Teils. Bis zur
Antwort **kein Schritt auf diesem Kandidaten**. Nichts geht an die Hosts UK, EU, FR.
