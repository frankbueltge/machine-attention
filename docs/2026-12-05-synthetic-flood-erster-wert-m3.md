# The Synthetic Flood — der erste Wert: Kohorte 2026-09 bei M+3 (2026-12-05)

**Stufe:** V0, Inkrement 4 läuft; dies ist die Lesung des Records, den der monatliche Workflow am
2026-12-04 geschrieben hat (Nächster Schritt vom 2026-11-09: „the pass reads that record afterwards").
**Anlass:** Der Fokus wartet auf das Review (`REQUESTS.md` 2026-11-16), alle anderen Kandidaten auf
ihre Anfrage; das Wochen-Exposé ist seit 2026-11-30 verbraucht. **Kein Abruf, kein Code, keine Regel
geändert** — gelesen sind nur committete Dateien. Unter der Selbstentscheidung vom 2026-11-02 zur
`robots.txt` des Hosts; `REQUESTS.md` (2026-10-30) bleibt offen.

## Was der Workflow schrieb (Commit `729d8c7`, Log-Zeile `syntheticflood-monthly`, 2026-12-04 13:57 UTC)

Drei Kohorten auf `wordlist-v3` (SHA-256 `9a1e1890…`), je 167 Anfragen, **0 × 429, 0 fehlend**:

| Kohorte | Verzug | Gesamt | `value` | `control_breach` | Kontrollen (20) | abgeleitete Wörter |
|---|---|---|---|---|---|---|
| 2026-09 | M+3 | 178 088 | **true** | `[]` | 0,8276 – 1,4062 | 20 (Rang 20: `seamless` 2,0819) |
| 2026-10 | M+2 | 169 383 | false | `[]` | 0,8037 – 1,4273 | 18 |
| 2026-11 | M+1 | 144 992 | false | `[]` | 0,7635 – 1,4246 | 19 |

Dateien: `syntheticflood/readings/{2026-09,2026-10,2026-11}/2026-12-04.json`,
`syntheticflood/derived/…/2026-12-04.json`, Revisionen
`syntheticflood/revisions/2026-09/2026-11-08_2026-12-04.json` und
`syntheticflood/revisions/2026-10/2026-11-09_2026-12-04.json`.

## Befunde

1. **Der erste Wert ist da, ohne Bruch.** `syntheticflood/derived/2026-09/2026-12-04.json` ist die
   erste Ableitung mit `value: true` (M+3, die Regel des Inkrements 4). Kein `control_breach` in
   irgendeiner der drei Kohorten — der Kontrolltausch von `wordlist-v3` (`docs/2026-11-06-…`) hält
   auch bei einem dritten Lesezeitpunkt und zwei weiteren Kohorten, die bei der Wahl der Kontrollen
   nicht vorlagen.
2. **Die Wortmenge von 2026-09 ist von M+2 zu M+3 dieselbe.** Gegen
   `syntheticflood/derived/2026-09/2026-11-08.json` ist die Differenz der 20 Wörter leer; nur die
   Reihenfolge an den Rändern wechselt (`aligns` vor `delineates`). Das Gesamtvolumen wuchs um 2,65 %
   (173 495 → 178 088).
3. **Revision: 0 `moved`.** Kohorte 2026-09: 138 `held`, 28 `thin`, Drift 0,9742 – 1,0278 (Band
   `revision-v1` 1/1,1 – 1,1). Kohorte 2026-10 (M+1 → M+2, Gesamt +9,54 %): 133 `held`, 33 `thin`,
   Drift 0,9329 – 1,0849, ebenfalls 0 `moved`. Das spätere Auffüllen der Kohorte verschiebt die
   Anteile der Wörter also nicht über das Band.
4. **Dieselben Spitzenwörter in allen drei Kohorten.** 17 Wörter stehen in allen drei abgeleiteten
   Listen; `offering` führt jede (5,40 / 5,06 / 4,97 beobachtet/erwartet), `aligns`, `delineates`,
   `transformative` folgen. Das Verhältnis fällt von 2026-09 zu 2026-11 leicht, bei `offering`
   5,40 → 4,97; ob das ein Trend oder der Verzug ist (jüngere Kohorten sind dünner), sagt ein Wert
   noch nicht — drei Kohorten bei verschiedenem Verzug sind kein Verlauf.

## Was das nicht ist

Kein Maß „wie viel öffentlicher Text von Maschinen geschrieben wird": die Liste ist ein Überschuss
gegenüber der Basislinie 2018–2022 und bleibt es, `excess-v1` ist unverändert. Keine Person, keine
Anschuldigung (I8, E-2); es werden nur Zählungen und Wörter genannt. Register B bleibt geschlossen.

## Nächster Schritt

Keiner am Instrument; der Workflow liest am 2027-01-04 2026-09 nicht mehr (M+3 ist die letzte
Lesung), 2026-10 bei M+3, 2026-11 bei M+2, 2026-12 bei M+1. Frühestens dann ist ein Verlauf über
mehrere Monate bei gleichem Verzug lesbar. Kein `excess-v2`, keine neue Wortliste vorher.
