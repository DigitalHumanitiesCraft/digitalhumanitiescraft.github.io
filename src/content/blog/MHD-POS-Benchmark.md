---
layout: post
title: "Mittelhochdeutsch taggen mit Frontier-LLMs: Lehren aus einem Benchmark auf historischen Handschriften"
author: "Christian Steiner"
date: 2026-12-18
published: true

# Spezifische Metadaten für diesen Post
citation:
  type: "blog-post"
  container-title: "Digital Humanities Craft"
  URL: "https://dhcraft.org/excellence/blog/MHD-POS-Benchmark"
  language: "de"
  abstract: "Wie gut bestimmen aktuelle LLMs historische Wortarten auf unnormalisierten mittelhochdeutschen Handschriften ohne Spezialtraining? In 19 Hauptläufen (neun im 200-Token-Modus, zehn im Volltext) plus sechs Wiederholungsläufen und einem lokalen Vergleichsmodell auf 7.531 handgeprüften Wort-Tokens aus dem Referenzkorpus Mittelhochdeutsch (ReM v2.1) vergleiche ich aktuelle Konfigurationen von Gemini, GPT und Claude (einschließlich Claude Opus 5.6, Claude Sonnet 5.6 und Gemini Helium). Bei 200 Wort-Tokens pro Aufruf lassen sich acht Konfigurationen aller drei Familien statistisch nicht unterscheiden (92,05 bis 92,55 %), nur gemini-helium-low liegt nachweisbar zurück (91,30 %). Im Volltext erreicht gemini-4-neon-medium 92,91 % Rohgenauigkeit (95,60 % ohne die 310 Hilfsverb-Formen), mit claude-fable-5-2 nicht unterscheidbar daneben (92,84 % bzw. 95,53 %). Der Beitrag zeigt, wie groß die Lauf-zu-Lauf-Streuung ist (bis 0,41 Prozentpunkte), warum gut ein Drittel der Fehler aus dem Hilfsverb-Regelstreit stammt, weshalb elf von neunzehn Läufen nicht isoliert waren und was ein Zwei-Familien-Konsens leistet."

dublin_core:
  creator: "Christian Steiner"
  publisher: "Digital Humanities Craft"
  subject: ["Applied Generative AI", "LLM", "Digital Humanities", "Middle High German", "POS Tagging", "Benchmarking", "Critical Expert in the Loop"]
  description: "Benchmark mit Gemini 4, Gemini Helium, GPT-6, Claude 5 und einem lokalen Modell auf 7.531 handgeprüften Wort-Tokens aus mittelhochdeutschen Handschriften: Lehren zu Modellwahl, Lauf-zu-Lauf-Streuung, Kontextlänge, Tagset-Konflikten und Harness-Isolation."
  type: "Blogpost"
  format: "text/html"
  rights: "CC BY 4.0"
  language: "de"

coins_data:
  rft_type: "blogPost"

website_title: "Digital Humanities Craft"
website_type: "Blog"
short_title: "Mittelhochdeutsch taggen mit Frontier-LLMs"
abstract: "Wie gut bestimmen aktuelle LLMs historische Wortarten auf unnormalisierten mittelhochdeutschen Handschriften ohne Spezialtraining? In 19 Hauptläufen (neun im 200-Token-Modus, zehn im Volltext) plus sechs Wiederholungsläufen und einem lokalen Vergleichsmodell auf 7.531 handgeprüften Wort-Tokens aus dem Referenzkorpus Mittelhochdeutsch (ReM v2.1) vergleiche ich aktuelle Konfigurationen von Gemini, GPT und Claude (einschließlich Claude Opus 5.6, Claude Sonnet 5.6 und Gemini Helium). Bei 200 Wort-Tokens pro Aufruf lassen sich acht Konfigurationen aller drei Familien statistisch nicht unterscheiden (92,05 bis 92,55 %), nur gemini-helium-low liegt nachweisbar zurück (91,30 %). Im Volltext erreicht gemini-4-neon-medium 92,91 % Rohgenauigkeit (95,60 % ohne die 310 Hilfsverb-Formen), mit claude-fable-5-2 nicht unterscheidbar daneben (92,84 % bzw. 95,53 %). Der Beitrag zeigt, wie groß die Lauf-zu-Lauf-Streuung ist (bis 0,41 Prozentpunkte), warum gut ein Drittel der Fehler aus dem Hilfsverb-Regelstreit stammt, weshalb elf von neunzehn Läufen nicht isoliert waren und was ein Zwei-Familien-Konsens leistet."

schema_type: "BlogPosting"
keywords: ["Applied Generative AI", "LLM", "Digital Humanities", "Mittelhochdeutsch", "POS-Tagging", "Benchmark", "ReM", "MHDBDB", "Critical-Expert-in-the-Loop"]
---

> **Versionshinweis (18.12.2026, aktualisiert am 28.12.2026):** Nach der Behebung eines Parser-Fehlers bei Zeilenumbrüchen wurden alle Hauptläufe im [Benchmark-Repository](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark) neu berechnet und um Volltext-Läufe für Claude, Wiederholungsmessungen und einen lokalen Vergleich ergänzt. Am 21.12.2026 kamen die Auswertung der Dissenslisten, ein Test von `--effort high` und ein neuer Abschnitt zur Nachnutzung dazu. Am 28.12.2026 folgten zwölf weitere Läufe (zehn Hauptläufe und zwei Wiederholungsläufe) mit Claude Opus 5.6, Claude Sonnet 5.6 und Gemini Helium. Nicht mehr in den Tabellen stehen `claude-opus-5-5`, das durch Opus 5.6 abgelöst wurde, und `gpt-6.2-sol`, weil ich von OpenAI nur noch das Flaggschiff `gpt-6.3-astra` vergleiche.

Ich hätte vor diesem Experiment nicht unbedingt darauf gewettet, dass ausgerechnet `gemini-4-carbon-low` im Praxiseinsatz gewinnt (mit Abstand am schnellsten ohne Qualitätseinbußen). Unter acht aktuellen Konfigurationen aus allen drei Frontier-Modellfamilien (Claude [Anthropic], Gemini [Google] und GPT [OpenAI]) lief `gemini-4-carbon-low` an den Messtagen am schnellsten, wobei sich die Genauigkeit, also der eigentliche Zweck des Benchmarks, statistisch nicht unterscheiden ließ. Long story short: Die führenden Frontier-Modelle liegen beim POS-Tagging sehr eng beieinander, sind aber nicht gleich schnell.

Für meine Arbeit an der [Mittelhochdeutschen Begriffsdatenbank](https://mhdbdb.plus.ac.at/) (MHDBDB)[^1] mit knapp 700 TEI-Texten brauchte ich eine belastbare Antwort:

*Welches aktuelle LLM bestimmt historische Wortarten (Part-of-Speech, POS) heute am zuverlässigsten, und wie kann ich pragmatisch und mit vertretbarem Aufwand automatisch taggen lassen?*

Als historischer Orientierungswert galt bisher ein auf das Mittelhochdeutsche trainierter statistischer TreeTagger bei rund 91 % Genauigkeit[^2], allerdings auf anderen Texten und einem deutlich feineren Tagset. Für aktuelle LLMs fehlte ein offener Vergleich auf derselben Textbasis. Deshalb habe ich den [mhd-pos-tagging-benchmark](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark)[^3] gebaut. Dieser Beitrag vergleicht 19 Hauptläufe mit aktuellen Modellen (neun im 200-Token-Modus, zehn im Volltext). Neun davon stammen vom 18.12.2026, zehn vom 28.12.2026. Dazu kommen sechs Wiederholungsläufe zur Streuungsmessung und ein Vergleichslauf mit einem lokalen Open-Weights-Modell.

Als Goldstandard dient das [*Referenzkorpus Mittelhochdeutsch*](https://www.linguistics.rub.de/rem/) (ReM v2.1)[^4] im Austauschformat [CorA-XML](https://cora.readthedocs.io/en/latest/). Es bewahrt diplomatische Handschriftenschreibung samt langem *s* (`ſ`), Ergänzungsklammern (`up[e]keit`) und Diakritika, während zusammengezogene Formen wie `anſine` in einzelne Wort-Tokens aufgelöst sind. Gemeint sind im Folgenden linguistische Wort-Tokens im Text, nicht die Subwort-Tokens der LLM-Abrechnung (diese tauchen später explizit als LLM-Input-Tokens auf). Ein kurzer Satz aus der *Kaiserchronik A* zeigt das Eingabeformat:

- **Eingabe:** `1. druhte`, `2. ſi`, `3. an`, `4. ſine`, `5. bruſte` *(„drückte sie an seine Brust“, handschriftlich `anſine`)*
- **Ausgabe:** `["VRB", "PRO", "PRP", "POS", "NOM"]` *(Vollverb, Pronomen, Präposition, Possessivum, Substantiv)*

Alle Läufe arbeiteten auf denselben acht festen ReM-Texten mit 7.531 auswertbaren Wort-Tokens[^5]. Eine versionierte [YAML-Zuordnungstabelle](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/src/mhd_pos_benchmark/mapping/hits_to_mhdbdb.yaml)[^6] übersetzt alle 73 im ReM vorkommenden HiTS-Tags[^7] deterministisch auf 16 auswertbare MHDBDB-Wortarten[^8]. Jedes LLM erhielt denselben Instruktionstext und musste eine reine JSON-Liste mit exakt einem Tag pro Wort zurückgeben (bei Abweichungen wiederholt der Parser den Aufruf bis zu dreimal).

<figure style="margin:1.5rem 0;">
<img src="/excellence/blog/img/mhd-pos-pipeline.svg" alt="Pipeline des MHD-POS-Tagging-Benchmarks von ReM v2.1 CorA-XML über die HiTS-zu-MHDBDB-Zuordnung und Agentic Harnesses bis zur statistischen Auswertung">
<figcaption class="image-caption">Abbildung 1: Aufbau der Benchmark-Pipeline von den diplomatischen ReM-v2.1-Daten über die deterministische Tagset-Zuordnung und Agentic Harnesses (vollständig isoliert nur bei Claude Code) bis zur statistischen Auswertung.</figcaption>
</figure>

## Was die neuen Läufe zeigen

Zur Einordnung der Namen: Bei Gemini 4 stehen `carbon` und `neon` für die mittlere und große Modellstufe. Die Zusätze `-low`, `-medium` und `-high` regeln die Thinking-Stufe, also wie viele interne Zwischenschritte das LLM vor der Antwort durchrechnet (oft auch Reasoning oder Test-Time Compute genannt[^9]). Neu ist Gemini Helium (`gemini-helium-low`, `gemini-helium-high`), das Google am 18.12.2026 vorgestellt hat. Dazu kommen `gpt-6.3-astra` von OpenAI und drei Anthropic-LLMs (`claude-fable-5-2`, `claude-opus-5-6`, `claude-sonnet-5-6`). Opus und Sonnet liefen mit der Thinking-Stufe `high` (über `--effort`), im Volltext zusätzlich mit `medium`, bei `claude-fable-5-2` galt der Default der CLI.

Um die 19 Hauptläufe ohne hohe API-Einzelabrechnung durchzuführen, habe ich die Frontier-LLMs über Agentic Harnesses im Abo angesprochen: Claude Code [Anthropic], Codex [OpenAI] und Antigravity [Google] sind solche Harnesses und umgeben ein LLM mit eigenen Anweisungen und Tools. Die Spalte `Harness` hält fest, über welche dieser Umgebungen ein Modell lief (warum das methodisch hochrelevant ist, zeige ich weiter unten). Die Spalte „Ohne Hilfsverb“ klammert die 310 Formen von *sein*, *haben* und *werden* aus. Der Grund ist ein Regelunterschied zwischen den beiden Tagsets: Das Referenzkorpus zählt diese Verben immer als Hilfsverb, die MHDBDB nur dann, wenn sie wirklich mit einem Partizip II stehen (Details dazu weiter unten).

**Standardvergleich (200 Wort-Tokens pro Aufruf, 42 Aufrufe je Lauf ohne Wiederholungen)**

| Modell | Harness | Roh | F1 | Ohne Hilfsverb | Zeit |
|---|---|---:|---:|---:|---:|
| `claude-fable-5-2` | Claude Code | **92,55&nbsp;%** | 0,8848 | **95,22&nbsp;%** | 19,1&nbsp;min |
| `gemini-4-carbon-low` | Antigravity | 92,54&nbsp;% | 0,8847 | 95,21&nbsp;% | 13,8&nbsp;min |
| `gemini-4-neon-medium` | Antigravity | 92,47&nbsp;% | **0,8918** | 95,13&nbsp;% | 51,2&nbsp;min |
| `gemini-4-neon-low` | Antigravity | 92,46&nbsp;% | 0,8833 | 95,11&nbsp;% | 19,8&nbsp;min |
| `gpt-6.3-astra` | Codex (medium) | 92,34&nbsp;% | 0,8820 | 94,99&nbsp;% | 17,0&nbsp;min |
| `claude-sonnet-5-6` | Claude Code (high) | 92,27&nbsp;% | 0,8816 | 94,92&nbsp;% | 19,8&nbsp;min |
| `gemini-helium-high` | Antigravity | 92,21&nbsp;% | 0,8844 | 94,83&nbsp;% | 65,5&nbsp;min |
| `claude-opus-5-6` | Claude Code (high) | 92,05&nbsp;% | 0,8760 | 94,68&nbsp;% | 16,3&nbsp;min |
| `gemini-helium-low` | Antigravity | 91,30&nbsp;% | 0,8708 | 93,89&nbsp;% | **10,3&nbsp;min** |

**Volltext-Modus (ganzes Dokument bis 2.000 Wort-Tokens, 8 Aufrufe je Lauf ohne Wiederholungen)**

| Modell | Harness | Roh | F1 | Ohne Hilfsverb | Zeit |
|---|---|---:|---:|---:|---:|
| `gemini-4-neon-medium` | Antigravity | **92,91&nbsp;%** | **0,8924** | **95,60&nbsp;%** | 19,7&nbsp;min |
| `claude-fable-5-2` | Claude Code | 92,84&nbsp;% | 0,8874 | 95,53&nbsp;% | 15,2&nbsp;min |
| `gemini-4-carbon-low` | Antigravity | 92,60&nbsp;% | 0,8901 | 95,28&nbsp;% | **3,8&nbsp;min** |
| `gpt-6.3-astra` | Codex (medium) | 92,50&nbsp;% | 0,8863 | 95,18&nbsp;% | 9,2&nbsp;min |
| `gemini-helium-high` | Antigravity | 92,40&nbsp;% | 0,8873 | 95,06&nbsp;% | 21,7&nbsp;min |
| `gemini-helium-low` | Antigravity | 92,29&nbsp;% | 0,8852 | 94,93&nbsp;% | 6,2&nbsp;min* |
| `claude-sonnet-5-6` | Claude Code (high) | 92,17&nbsp;% | 0,8807 | 94,86&nbsp;% | 21,5&nbsp;min |
| `claude-opus-5-6` | Claude Code (high) | 92,11&nbsp;% | 0,8811 | 94,77&nbsp;% | 13,8&nbsp;min |
| `claude-sonnet-5-6` | Claude Code (medium) | 91,95&nbsp;% | 0,8762 | 94,59&nbsp;% | 13,6&nbsp;min |
| `claude-opus-5-6` | Claude Code (medium) | 91,86&nbsp;% | 0,8780 | 94,50&nbsp;% | 12,7&nbsp;min |

<p class="image-caption" style="margin-top:0.5rem;text-align:left;">Tabelle 1: Alle 19 Hauptläufe auf denselben acht ReM-Texten (7.531 Wort-Tokens, Mehrheitsklassen-Baseline blind als Substantiv: 18,97 %). <code>Roh</code>: Rohgenauigkeit, <code>F1</code>: Macro-F1 über alle 16 Wortarten, <code>Ohne Hilfsverb</code>: annahmefreie Genauigkeit auf den 7.221 Wort-Tokens ohne die 310 Hilfsverb-Formen. <code>Zeit</code>: Laufzeit aus <code>run_metadata.json</code> (0 Timeouts). Im Volltext stehen für <code>claude-fable-5-2</code>, <code>gemini-4-carbon-low</code> und <code>claude-opus-5-6</code> (high) jeweils Lauf 1 von 3 (Mittelwerte: 92,86 %, 92,82 % und 92,17 %). Opus, Sonnet und Helium liefen am 28.12.2026, alle übrigen am 18.12.2026. * <code>gemini-helium-low</code> brach im Volltext beim ersten Start nach 4,3 Minuten ab, weil es für einen Text dreimal die falsche Zahl an Tags lieferte. Die 6,2 Minuten gelten nur für die vier Texte des zweiten Starts. Auch <code>gemini-4-neon-medium</code> brauchte bei 200 Wort-Tokens einen zweiten Start, seine Zeit gilt für sieben der acht Texte.</p>

<figure style="margin:1.5rem 0;">
<img src="/excellence/blog/img/mhd-pos-results.svg" alt="Zweipanel-Diagramm: Oben Genauigkeit mit 95-Prozent-Wilson-Konfidenzintervallen für alle 19 Hauptläufe, unten gemessene Gesamtlaufzeit gegen Genauigkeit mit Pareto-Front">
<figcaption class="image-caption">Abbildung 2: Genauigkeit mit 95-%-Wilson-Konfidenzintervallen (oben) und protokollierte Gesamtlaufzeit im Agentic Harness gegen Genauigkeit (unten) für alle 19 Hauptläufe. Kreise = 200-Token-Abschnitte, Rauten = Volltext.</figcaption>
</figure>

Alle Paarvergleiche wurden per exaktem McNemar-Test, gepaartem Satz-Bootstrap (756 ReM-Sätze, 10.000 Resamples) und Holm-Bonferroni-Korrektur geprüft[^10]. Die Tests fallen deutlich nüchterner aus als jede rohe Rangliste. Bei 200 Wort-Tokens überstehen 8 von 36 Paaren beide Ebenen (*p* < 0,05), im Volltext 10 von 45. Bei 200 Wort-Tokens liegt nur `gemini-helium-low` nachweisbar zurück, und zwar hinter allen acht anderen Konfigurationen. Unter diesen acht (92,05 bis 92,55 %) ist keiner der 28 Unterschiede statistisch nachweisbar. Im Volltext liegen `gemini-4-neon-medium` und `claude-fable-5-2` nachweisbar vor allen vier Läufen von Opus 5.6 und Sonnet 5.6 (0,68 bis 1,05 Punkte). Außerdem bleiben der Vorsprung von `gemini-4-carbon-low` vor Opus 5.6 mit `medium` (0,74 Punkte) und, sehr knapp, der von `gemini-4-neon-medium` vor `gemini-helium-high` (0,50 Punkte) bestehen. Keines der drei neuen Modelle liegt also vorn. Ob Opus 5.6 besser oder schlechter taggt als sein Vorgänger 5.5, habe ich nicht getestet. Ohne die 310 Hilfsverb-Formen ergeben sich dieselben nachweisbaren Unterschiede, im Volltext zusätzlich `gemini-4-neon-medium` vor `gemini-helium-low`.

Wie vorsichtig man selbst mit einem halben Prozentpunkt umgehen muss, zeigt die Wiederholungsmessung über je drei identische Volltext-Läufe:

| Modell (Volltext) | Lauf 1 | Lauf 2 | Lauf 3 | Mittel | Spannweite | Identisch in 3/3 |
|---|---:|---:|---:|---:|---:|---:|
| `claude-fable-5-2` | 92,84&nbsp;% | 92,95&nbsp;% | 92,78&nbsp;% | 92,86&nbsp;% | 0,17&nbsp;Pkt. | 98,66&nbsp;% |
| `gemini-4-carbon-low` | 92,60&nbsp;% | 92,83&nbsp;% | 93,02&nbsp;% | 92,82&nbsp;% | 0,41&nbsp;Pkt. | 97,70&nbsp;% |
| `claude-opus-5-6` | 92,11&nbsp;% | 92,15&nbsp;% | 92,26&nbsp;% | 92,17&nbsp;% | 0,15&nbsp;Pkt. | 97,82&nbsp;% |

<p class="image-caption" style="margin-top:0.5rem;text-align:left;">Tabelle 2: Lauf-zu-Lauf-Streuung bei drei identischen Volltext-Durchläufen (7.531 Wort-Tokens). Identisches Tag in allen drei Läufen: 7.430 Wort-Tokens bei <code>claude-fable-5-2</code>, 7.358 bei <code>gemini-4-carbon-low</code> und 7.367 bei <code>claude-opus-5-6</code>.</p>

Zwei Läufe desselben Modells weichen bei `claude-fable-5-2` auf 61 bis 72 Wort-Tokens voneinander ab, bei `claude-opus-5-6` auf 100 bis 120 und bei `gemini-4-carbon-low` auf 100 bis 138. Zwischen Lauf 1 und Lauf 3 von `gemini-4-carbon-low` liefert der übliche Paartest *p* = 0,0046 (unkorrigiert) für exakt dasselbe LLM. Das heißt: Abstände unter rund einem halben Prozentpunkt lassen sich mit einem Einzellauf schlicht nicht belegen, sodass auch der Vorsprung von `gemini-4-neon-medium` vor `gemini-helium-high` (0,50 Punkte) keine Rangfolge begründet. Beim Rückstand von Opus 5.6 stützen dagegen auch die Wiederholungen den Befund: Sein bester Lauf (92,26 %) liegt unter dem schwächsten von `claude-fable-5-2` (92,78 %).

Wenn sich so viele Konfigurationen in der Genauigkeit nicht sauber trennen lassen, zählt im Arbeitsalltag die Geschwindigkeit. An den Messtagen lag `gemini-4-carbon-low` hier klar vorn: 3,8 Minuten im Volltext (`gpt-6.3-astra` brauchte 9,2 Minuten) und 13,8 Minuten bei 200 Wort-Tokens. Dort war nur `gemini-helium-low` mit 10,3 Minuten schneller, das aber nachweisbar schlechter taggt. Dieser Tempo-Vorteil hat allerdings Einschränkungen. Die Laufzeit schwankt stark (`carbon-low` brauchte in den drei Volltext-Läufen 3,8, 10,8 und 3,8 Minuten, in einer früheren Messung sogar 27 Minuten), weil Abbildung 2 immer Rechenzeit und wechselnde Anbieter-Wartezeiten zusammen misst. Außerdem streut `carbon-low` stärker als `claude-fable-5-2` (0,41 statt 0,17 Punkte).

*Wie weit liegen Frontier-LLMs damit vor einem lokalen Open-Weights-Modell auf Alltagshardware?*

Als Referenz lief `qwen2.5:14b` über Ollama auf einem Laptop mit 8 GB Grafikspeicher und erreichte 62,65 % Genauigkeit (4.718 von 7.531 Wort-Tokens, Macro-F1 0,5654, 99,7 Minuten, gegenüber 18,97 % Mehrheitsklassen-Baseline). Dabei musste die Abschnittslänge wegen Zählfehlern auf längeren Listen auf 20 statt 200 Wort-Tokens gesenkt werden, 34 Abschnitte wurden nach drei Fehlversuchen halbiert (381 Chunks als 415 Teile getaggt), und das Modell lief bei Temperatur 0 direkt über die API ohne Harness. Zwischen 14B-Lokalmodellen und Frontier-LLMs liegen auf diplomatischen Handschriften damit noch Welten.

## Stolperfallen im Setup: Parser-Bugs, Thinking-Stufen und Kontextlänge

In den ersten zwölf Läufen einer früheren Fassung dieses Benchmarks hatte sich ein unscheinbarer Parser-Fehler eingeschlichen: Bei 235 von 7.531 Wort-Tokens (3,12 %), die in der Handschrift über einen Zeilenumbruch laufen, übergab das Skript nur den ersten Wortteil (`heili` statt `heiligo`, `be⸗` statt `be⸗[uan]gen`). Nach der Behebung stiegen alle sieben damals erneut gemessenen Chunk-200-Konfigurationen (einschließlich der inzwischen abgelösten Modelle) um +0,39 bis +1,39 Prozentpunkte, am stärksten die zuvor zurückliegenden Modelle (etwa `claude-fable-5-2` von 91,16 auf 92,55 %). Auf den 235 vormals gekürzten Wörtern erreichten die Läufe vom 18.12.2026 90 bis 94 % statt 64 bis 82 %. Ihre Spannweite schrumpfte dort von 14,5 auf 2,1 Prozentpunkte und über das gesamte Korpus von 2,10 auf 1,21 Prozentpunkte. Ein erheblicher Teil der früheren Rangfolge maß schlicht, welches LLM eine mittelhochdeutsche Silbe besser errät.

Bei den Thinking-Stufen zahlen sich mehr interne Zwischenschritte beim seriellen Tagging selten aus. Bei `gemini-4-neon` (200 Wort-Tokens) liegen `medium` (92,47 %) und `low` (92,46 %) um 0,01 Prozentpunkte auseinander, während sich die Laufzeit mehr als verdoppelt (51,2 statt 19,8 Minuten). Auch im Volltext bringt die höhere Stufe bei Opus 5.6 (+0,25 Punkte), Sonnet 5.6 (+0,21) und Gemini Helium (+0,12) keinen nachweisbaren Vorsprung. Die Ausnahme ist Gemini Helium bei 200 Wort-Tokens: Dort liegt `high` um 0,90 Punkte vor `low`, und dieser Abstand bleibt auch nach der Holm-Korrektur bestehen. Noch höhere Stufen (`carbon-medium`, `neon-high`, `carbon-high`) scheiterten in Proben am 17.12.2026 an Timeouts: Schon am zweiten Text brachen sie dreimal nach fünf Minuten ab, und selbst bei einem 15-Minuten-Limit brauchte `carbon-high` schon für die 94 Wörter des ersten Texts rund fünf Minuten und brach am zweiten erneut ab. In den 19 Hauptläufen gab es keinen einzigen Timeout.

Auch beim Volltext-Kontext schrumpft der Effekt mit vollständigen Wortformen deutlich. Von den acht Konfigurationen, die in beiden Modi liefen, gewinnen im Volltext zwar sieben, im Mittel aller acht sind es aber nur +0,26 Prozentpunkte. Dass ganze Sätze im Einzelfall trotzdem helfen, zeigt ein echter Schnitt aus den *Pierpont Morgan-Bildbeischriften* nach Wort 400:

> *„rebecca irme ſun iacob ein moſ **daz** | er z vor ſinen vat͛ trage“*  
> *(„Rebekka [bereitet] ihrem Sohn Jakob ein Mus, **damit** er es vor seinen Vater trage“, handschriftlich `erz`, aufgelöst in `er` + `z`)*

Ohne den folgenden Nebensatz tippten im 200-Token-Modus sowohl `gemini-4-carbon-low` als auch `claude-fable-5-2` auf Pronomen (`PRO`). Im Volltext sahen beide den ganzen Satz und korrigierten `daz` auf unterordnende Konjunktion (`SCNJ`). Zugleich liefen sechs von acht Konfigurationen im Volltext schneller als mit 200 Wort-Tokens (8 statt 42 Einzelaufrufe).

## Ein Drittel der Fehler ist ein Regelstreit

Im stärksten Volltext-Lauf (`gemini-4-neon-medium`, 92,91 %) weichen 534 von 7.531 Wort-Tokens vom gemappten ReM-Goldstandard ab. Fast die Hälfte dieser Abweichungen entsteht jedoch durch unterschiedliche Tagging-Regeln zwischen ReM und MHDBDB.

<figure style="margin:1.5rem 0;">
<img src="/excellence/blog/img/mhd-pos-errors.svg" alt="Gestapelter Balken zur Aufteilung der 534 Fehler von gemini-4-neon-medium im Volltext-Modus: 211 Hilfsverb-Konflikte laut Heuristik und 55 weitere Tagset-Regeln (zusammen 266 bzw. 49,8 Prozent) gegenüber 268 sprachlichen Fehlern und Übrigen (50,2 Prozent)">
<figcaption class="image-caption">Abbildung 3: Zerlegung aller 534 Abweichungen im stärksten Volltext-Lauf (<code>gemini-4-neon-medium</code>). Allein der Hilfsverb-Konflikt macht über alle 19 Hauptläufe 33 bis 40 % der gezählten Fehler aus. Zusammen mit vier weiteren Tagset-Regeln kommt der Spitzenlauf laut Heuristik auf 266 von 534 Abweichungen (49,8 %).</figcaption>
</figure>

Der größte Einzelblock in jedem Lauf ist Hilfsverb (`VEX`) als Vollverb (`VRB`) getaggt: 211 bis 217 der 310 Hilfsverb-Formen über alle 19 Hauptläufe, also 33 bis 40 % der gezählten Fehler (im Spitzenlauf 216 von 534 bzw. 40,4 %). Ein Satzpaar erklärt das Muster:

- *„er **ist** komen“* („er ist gekommen“): in HiTS und MHDBDB ein Hilfsverb (`VEX`).
- *„er **ist** guot“* („er ist gut“): in HiTS weiterhin als Hilfsverb-Form klassifiziert, in der MHDBDB dagegen ein Vollverb (`VRB`).

Laut einer Satz-Heuristik (`mhd-bench vex-audit`)[^11] gehen 211 der 216 Hilfsverb-Abweichungen im Spitzenlauf auf diesen Regelkonflikt zurück (ohne die 310 Hilfsverb-Formen steigt der Spitzenlauf auf 95,60 %), und zusammen mit vier weiteren Tagset-Unterschieden (55 Fälle, etwa *sant* vor Namen oder *niht*)[^12] machen Richtlinienkonflikte fast die Hälfte aller Abweichungen aus (266 von 534 bzw. 49,8 %).

Wo die LLMs tatsächlich sprachlich stolpern, zeigen Gattung und Einzeltext. Prosa liegt in allen 19 Hauptläufen 2,2 bis 3,5 Prozentpunkte vor gereimter Versdichtung. Der schwierigste Text in allen 19 Hauptläufen sind die *Idsteiner Sprüche der Väter* (86,90 bis 89,20 %, im Spitzenlauf 142 Abweichungen)[^13]. Neben 61 Hilfsverb-Fällen (*„du habis ni so“*, *„er wird cranc“*) fallen dort zwei weitere Hürden auf (teils erneut Regelkonflikte): getrennt geschriebene Pronominaladverbien wie *„war umbe“* oder *„da uone“* („davon“), deren zweiten Teil die LLMs als Präposition lesen, und rheinfränkische Demonstrativa vor Substantiven wie *„an dir ſtrazin“* („auf dieser Straße“). Im Gesamtkorpus bleibt genau diese Grenze zwischen Determinativ (`DET`) und Pronomen (`PRO`), etwa bei *der*, *diser*, *alle* und *manec* (59 Fälle im Spitzenlauf), die häufigste echte Mehrdeutigkeit.

## Die eigene Harness-Falle: Elf von neunzehn Läufen sind nicht isoliert

Alle 19 Hauptläufe liefen über Agentic Harnesses im Abo (`claude`, `codex`, Antigravity-CLI `agy`) statt über direkte API-Abrechnung. Das macht Vergleiche in den DH bezahlbar, birgt aber eine gravierende Falle: Während ein direkter API-Aufruf nur den Prompt sendet, schicken Agentic Harnesses standardmäßig lokale Projektdateien (`CLAUDE.md`, `AGENTS.md`), Benutzerregeln, Skills und Werkzeuge mit[^14]. Ohne wirksame Abschaltung führen zwei Forschende denselben Benchmark mit völlig unterschiedlichem Hintergrundkontext aus.

Bei Claude Code wurde das drastisch sichtbar: Ohne Isolations-Flags schickte `claude -p` über 58.000 LLM-Input-Tokens aus Projekt- und Benutzerkonfiguration mit und beantwortete eine Kontrollfrage über das Testkorpus direkt aus der Repo-Doku[^15]. Selbst in einem leeren Verzeichnis blieben ohne `--setting-sources ""` noch 16.079 Tokens Overhead aus meinem persönlichen Setup unter `~/.claude/`. Erst das volle Preset drückte den Wert auf 607 bis 769 LLM-Input-Tokens:

```bash
claude -p --output-format json --model claude-fable-5-2 \
  --tools "" --strict-mcp-config --disable-slash-commands \
  --setting-sources "" --system-prompt "$SYSTEM_PROMPT"
```

Eine Isolations-Prüfung über alle drei Presets (offen in [cli_presets.py](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/src/mhd_pos_benchmark/adapters/cli_presets.py)) zeigte jedoch, dass nur die 8 Hauptläufe über Claude Code wirklich isoliert liefen. Die übrigen 11 Läufe (9 über Antigravity, 2 über Codex) laden weiterhin globale Benutzerregeln mit, und schon für einen einzigen Satz schickt Codex dabei rund 14.000 LLM-Input-Tokens Overhead.

Ob der Harness selbst das Ergebnis verschiebt, bleibt offen: Läuft dasselbe Claude-Modell (`claude-opus-5-5`, 200 Wort-Tokens) einmal isoliert über Claude Code und einmal über Antigravity (das ebenfalls Claude-Modelle anbietet), liegen beide Wege zwar 0,54 Prozentpunkte auseinander (91,89 vs. 91,34 %), doch der Unterschied übersteht die Holm-Korrektur nicht (*p* = 0,061) und beruht auf je nur einem Lauf.

## Fazit

Für ein langfristiges Korpusprojekt wie die MHDBDB zählt ein verlässlicher *Critical-Expert-in-the-Loop*-Workflow[^16]. Koppelt man das Volltext-Paar `gemini-4-carbon-low` und `gpt-6.3-astra`, vergeben beide auf 97,52 % der Wort-Tokens (7.344 von 7.531) exakt dasselbe Tag bei 93,86 % Rohgenauigkeit (von 451 gemeinsamen Abweichungen sind 213 der bekannte Hilfsverb-Konflikt). Nur 187 Wort-Tokens (2,48 %) erzeugen Dissens, und die Fehler verteilen sich ausgeglichen zwischen beiden Modellen[^17]. Bei den beiden stärksten Volltext-Läufen (`gemini-4-neon-medium` und `claude-fable-5-2`) schrumpft die Dissensliste sogar auf 138 Wort-Tokens (98,17 % Konsens).

Für die Praxis empfiehlt sich der Vergleich zweier verschiedener Modellfamilien (etwa Gemini + GPT): Beide widersprechen sich häufiger als zwei Durchläufe desselben Modells und fischen pro Zusatzlauf daher mehr Abweichungen heraus (bei `gemini-4-carbon-low` 106 statt 79, bei `claude-fable-5-2` 86 statt 40). Wer nur Zugang zu einem einzigen Modell hat, gewinnt aber auch schon durch einen zweiten eigenen Durchlauf eine treffsichere Prüfliste (in beiden Varianten weichen 57 bis 68 % der strittigen Wörter tatsächlich vom Goldstandard ab). Trotzdem gilt: Auch ein starkes Modellpaar wie Gemini + GPT erfasst nur rund ein Fünftel aller Abweichungen (19 bis 20 %, ohne Hilfsverben 30 bis 32 %), weil sich beide Modelle bei den übrigen gemeinsam irren.

Grenzen dieses Benchmarks:

- **Rangfolgen bei Abständen unter ~0,5 Prozentpunkten:** Varianz ist nur für drei Modelle im Volltext gemessen (bis 0,41 Punkte), nicht für die übrigen und nicht bei 200 Wort-Tokens.
- **Saubere Trennung von Modell und Harness:** Elf von neunzehn Hauptläufen waren nicht isoliert, und die Wirkung der Thinking-Stufe (`--effort high` gegen `medium`) ist nur mit einzelnen Laufpaaren geprüft (kein nachweisbarer Unterschied).
- **Abo-Bedingungen:** Ohne feste API-Parameter (`temperature=0`, Seed) schwanken Antworten, Laufzeiten enthalten Anbieter-Wartezeiten, und Nutzungslimits sind nicht mitgemessen. Zwischen den beiden Messtagen liegen zehn Tage, in denen sich Claude Code und die Antigravity-CLI aktualisiert haben.
- **Verallgemeinerbarkeit auf das ganze Mittelhochdeutsche:** Ein Satz-Bootstrap (756 Sätze) erlaubt bei nur acht Texten (acht von zehn zufällig gezogenen Texten bis maximal 1.775 Tokens, die beiden längsten fielen in einem frühen Lauf weg) keinen Schluss auf das Korpus als Ganzes. Soweit im ReM datiert, stammen die Werke aus dem 11./12. Jahrhundert, die Handschriften aber für 70,6 % der Wort-Tokens aus dem 13. Jahrhundert. Geistliche Texte dominieren, höfische Epik und Fachprosa fehlen, und da ReM v2.1 seit 2024 offen im Netz liegt, ist Trainingsdaten-Kontamination nicht auszuschließen.
- **Direkte Baselines:** TreeTagger und historische Encoder wie GHisBERT[^18] liefen nicht im selben Setup mit, und die menschliche Inter-Annotator-Übereinstimmung im ReM ist für diese acht Texte unbekannt.

Für eigene DH-Projekte nehme ich vier Praxiserfahrungen mit:

Erstens lohnt es sich, vor jeder Rangliste die Eingabe-Pipeline zu prüfen und Wiederholungsläufe einzuplanen, denn ein einzelner Zeilenumbruch-Bug kann Abstände verzerren und erst Mehrfachläufe zeigen die Rauschgrenze (~0,5 Punkte).

Zweitens sind ganze Dokumente meist schneller als starre Schnitte und brachten bei sieben von acht Konfigurationen leicht höhere Werte (meist im Rahmen der Eigenstreuung), auch wenn `gemini-helium-low` und `claude-sonnet-5-6` sich auf den langen Listen mehrmals verzählten.

Drittens lohnt sich eine genaue Fehleranalyse: Erst wenn man Abweichungen nach Fehlertypen aufschlüsselt, lassen sich zum Beispiel reine Regelunterschiede zwischen Tagsets von echten sprachlichen Hürden trennen.

Viertens muss Harness-Isolation gemessen werden: Ein leeres Verzeichnis allein isoliert keinen Agentic Harness, und selbst ein einziger Satz kann über 14.000 LLM-Input-Tokens Overhead auslösen.

In der MHDBDB, wo TEI-Verweise auf das Wörterbuch (`@lemmaRef`) die möglichen Wortarten bereits eingrenzen, ist die Wahl damit entspannt: Ein schnelles Volltext-LLM aus der Spitzengruppe (`gemini-4-carbon-low`) als Haupt-Tagger, abgesichert durch einen zweiten Durchlauf oder ein zweites LLM aus einer anderen Familie und menschliche Prüfung auf der kleinen Restmenge. Weil beide Modelle sich aber oft gemeinsam irren, lohnt sich zusätzlich eine kleine Stichprobe aus den Fällen, bei denen sie sich einig sind: Sie zeigt, ob systematische Fehler im Prompt stecken, und macht die tatsächliche Restfehlerquote sichtbar.

## Selbst ausprobieren und nachnutzen

Welches der LLMs, zu denen ich Zugang habe, taggt mittelhochdeutsche Texte am besten? Diese Frage beantwortet das Repository jetzt auch für andere. Nach dem Klonen (Voraussetzung ist das Programm `uv`) testet `uv run mhd-bench try` die eigenen Modelle an den acht ReM-Texten und gibt eine Empfehlung. `uv run mhd-bench tag mein-text.txt --models claude:opus` taggt danach die eigene Transkription und schreibt eine Excel-Tabelle. Wer lieber einen KI-Agenten arbeiten lässt, findet im README einen fertigen Text zum Einfügen.

Die Testtexte sind überwiegend geistlich, auf anderen Texten kann die Reihenfolge anders ausfallen. Prüfen lässt sich das mit zwei Modellen und einer Liste ihrer Streitfälle (`mhd-bench decide`) oder mit einem eigenen Goldstandard (`mhd-bench try --gold`). Bei Claude, GPT und Gemini geht der Text an den jeweiligen Anbieter, nur ein lokales Modell behält ihn auf dem eigenen Rechner.

Der gesamte Benchmark steht offen unter CC BY-NC-SA 4.0 im GitHub-Repository [DigitalHumanitiesCraft/mhd-pos-tagging-benchmark](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark) bereit, inklusive der HiTS-zu-MHDBDB-Zuordnung, aller Presets, Analyse-Befehle und der eingefrorenen Vorhersagen samt Reproduktions-Skript. Alle Genauigkeitswerte dieses Beitrags lassen sich damit ohne eigenen Modellaufruf nachrechnen. Die acht Testtexte liegen unter CC BY-SA 4.0 bei. Auf der [Webseite zum Benchmark](https://dhcraft.org/mhd-pos-tagging-benchmark/) stehen die Ergebnisse interaktiv bereit, zusammen mit einer Anleitung, wie man eigene LLMs und Texte testet.

<details>
<summary>Zum Nachrechnen: vollständiger Benchmark-Prompt und technische Übergabe</summary>

Alle LLMs erhielten denselben aufgabenspezifischen Instruktionstext aus [prompt_template.py](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/src/mhd_pos_benchmark/adapters/prompt_template.py). Claude Code übergibt diesen Block getrennt über `--system-prompt`, während die Harnesses von Antigravity und Codex ihn aus Kompatibilitätsgründen als `REFERENCE`-Abschnitt hinter die nummerierte Wortliste in den normalen Prompt einbetten.

```text
You are a specialist in Middle High German (MHG) linguistics. Your task is to assign a Part-of-Speech tag to each word in a MHG text.

## Valid Tags (closed set — use ONLY these)

| Tag  | Category                  | Examples                              |
|------|---------------------------|---------------------------------------|
| NOM  | Noun                      | acker, zît, minne                     |
| NAM  | Proper noun               | Uolrîch, Wiene, sant (before names)  |
| ADJ  | Adjective                 | grôz, schoene, guot                   |
| ADV  | Adverb                    | schone, vil, sêre, als (comparative)  |
| DET  | Determiner                | der, diu, daz, ein, diser, jener      |
| POS  | Possessive                | mîn, dîn, unser                       |
| PRO  | Pronoun                   | ich, ez, wir, relative pronouns       |
| PRP  | Preposition               | ûf, zuo, under, durch                 |
| NEG  | Negation                  | niht, nit, ne, en, âne                |
| NUM  | Numeral                   | zwô, drî                              |
| SCNJ | Subordinating conjunction | daz (clause), ob, swenne              |
| CCNJ | Coordinating conjunction  | und, oder, aber, ouch                 |
| VRB  | Full verb                 | liuhten, varn, machen                 |
| VEX  | Auxiliary verb            | haben/sîn/werden + Partizip II        |
| VEM  | Modal verb                | müezen, suln, kunnen                  |
| INJ  | Interjection              | ahî, owê, jâ, nein                   |

## Critical Distinctions

- **DET vs PRO**: DET modifies a noun (der man), PRO replaces a noun (der = he).
- **DET vs SCNJ**: daz + noun → DET; daz introducing verb-final clause → SCNJ.
- **VRB vs VEX**: VEX only with Partizip II (hât gesehen). Copula sîn + ADJ/NOM → VRB.
- **NEG**: niht, nit, nich, ne, en are ALWAYS NEG, never PRO.
- **NAM**: sant before proper names → NAM, not ADJ.
- **ADV**: comparative als/wie → ADV, not conjunction. vür wâr → ADV.
- **POS**: mîn, dîn, sîn, unser → POS (separate class, not DET).

## Output Format

Return ONLY a JSON array of tags, one per word, in the same order as the input. No explanations, no markdown, no extra text. Example:

Input:
1. sô
2. sprach
3. der
4. rîter
Output: ["ADV", "VRB", "DET", "NOM"]
```

</details>

[^1]: Zeppezauer-Wachauer, K. und Schmidt, K. M. (2026). *Mittelhochdeutsche Begriffsdatenbank (MHDBDB): TEI-XML Repository. Mittelhochdeutsche Texte mit semantischen Annotationen* (Version 1.1.0). Universität Salzburg und Digital Humanities Craft. DOI: [10.5281/zenodo.20627656](https://doi.org/10.5281/zenodo.20627656), Web: [https://mhdbdb.plus.ac.at/](https://mhdbdb.plus.ac.at/) und [https://dhcraft.org/mhdbdb-tei-only/](https://dhcraft.org/mhdbdb-tei-only/).
[^2]: Schulz, S. und Ketschik, N. (2019). From 0 to 10 million annotated words: Part-of-Speech-Tagging for Middle High German. *Language Resources and Evaluation*, 53(4): 837–863. Zur Einordnung historischer Textnormalisierung und bestehender Deutsch-NLP-Pipelines siehe auch Bollmann, M. (2019), *NAACL-HLT 2019*, S. 3885–3898, sowie Ortmann, K., Roussel, A. und Dipper, S. (2019), *KONVENS 2019*, S. 212–222.
[^3]: Code, HiTS-zu-MHDBDB-Zuordnung, Presets, Analyse-Befehle (`mhd-bench compare --stats`, `mhd-bench vex-audit`), eingefrorene Vorhersagen (`runs/v2-2026-12/` mit `scripts/reproduce_v2_2026_12.sh`, `runs/frontier-2026-12-28/` mit `scripts/reproduce_frontier_2026_12_28.sh`, archivierte erste Runde unter `runs/paper-2026-12/`) und Test-Suite unter [mhd-pos-tagging-benchmark](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark) (CC BY-NC-SA 4.0, Läufe vom 18.12.2026 auf `main` ab Commit `9d54cad`, Läufe vom 28.12.2026 auf Code-Commit `83d08ba`). Methodisch orientiert sich das Design an den EvaLatin-Kampagnen: Sprugnoli, R., Passarotti, M., Cecchini, F. M. und Pellegrini, M. (2020). Overview of the EvaLatin 2020 Evaluation Campaign. *LT4HALA @ LREC 2020*, S. 105–110.
[^4]: Roussel, A., Klein, T., Dipper, S., Wegera, K.-P. und Wich-Reif, C. (2024). *Referenzkorpus Mittelhochdeutsch (1050–1350), Version 2.1*. ISLRN 937-948-254-174-0. CC BY-SA 4.0. [https://www.linguistics.rub.de/rem/](https://www.linguistics.rub.de/rem/). Zur ReM-spezifischen Struktur der CorA-XML-Dateien siehe außerdem [CORA-XML-FORMAT.md](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/docs/CORA-XML-FORMAT.md).
[^5]: Die acht fest über `--documents` ausgewählten ReM-Texte umfassen 8.741 Gesamt-Wort-Tokens (7.531 auswertbar, 1.210 ausgeschlossen): drei Prosatexte (*Brieger Psalmenfragmente* `M040`, *Predigtfragmente* `M174`, *Pierpont Morgan-Bildbeischriften* `M255`), vier Verstexte (*Kaiserchronik A Fragment S* `M121S`, *Idsteiner Sprüche der Väter* `M114`, *Auslegung des Vaterunser* `M021`, *Pfaffe Lambrecht: Tobias* `M226`) und den *Bamberger Blutsegen* (`M033`) als Prosa-Vers-Mischform.
[^6]: Vollständige Zuordnungstabelle unter [hits_to_mhdbdb.yaml](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/src/mhd_pos_benchmark/mapping/hits_to_mhdbdb.yaml) und Dokumentation unter [TAGSET-MAPPING.md](https://github.com/DigitalHumanitiesCraft/mhd-pos-tagging-benchmark/blob/main/docs/TAGSET-MAPPING.md).
[^7]: Dipper, S., Donhauser, K., Klein, T., Linde, S., Müller, S. und Wegera, K.-P. (2013). HiTS: ein Tagset für historische Sprachstufen des Deutschen. *Journal for Language Technology and Computational Linguistics (JLCL)*, 28(1): 85–137.
[^8]: Im Gesamtkorpus (406 Dokumente, 2.579.276 Wort-Tokens) deckt die Zuordnung 2.122.630 Wort-Tokens (82,3 %) ohne ungemapptes Tag ab. Bewusst ausgeschlossen sind Interpunktion (`$_`), unannotierte Stellen (`--`), Fremdsprachliches (`FM`) und explizit mehrdeutige Konjunktionen (`KO*`). Drei der 19 MHDBDB-Kategorien (`CNJ`, `IPA`, `DIG`) haben keine direkte statische Entsprechung in HiTS und gehören nicht zum geschlossenen 16er-Ausgabeset.
[^9]: Zum Paradigma des *Test-Time Compute* (mehr Rechenzeit bei der Antwortgenerierung statt größerer Modellgewichte) siehe Snell, C., Lee, J., Xu, K. und Kumar, A. (2024). Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters. *arXiv:2408.03314*, [https://arxiv.org/abs/2408.03314](https://arxiv.org/abs/2408.03314), sowie die Einordnung von Reasoning-Modellen im DHCraft-Beitrag [System 1.42](https://dhcraft.org/excellence/blog/System1-42/).
[^10]: Alle Paarvergleiche wurden auf drei Ebenen gerechnet: exakter Binomial-McNemar-Test auf den 7.531 Wort-Tokens (McNemar, Q., 1947, *Psychometrika*, 12(2): 153–157. Konfidenzintervalle in Abbildung 2 nach Wilson, E. B., 1927, *JASA*, 22(158): 209–212), gepaarter Cluster-Bootstrap über 756 ReM-Sätze (10.000 Resamples, innerhalb der Texte gezogen) und Holm-Bonferroni-Korrektur innerhalb jeder Abschnittslänge. Im 200-Token-Modus überstehen 8 von 36 Paaren beide Ebenen (alle acht übrigen Konfigurationen gegen `gemini-helium-low`), im Volltext 10 von 45 (`gemini-4-neon-medium` und `claude-fable-5-2` vor allen vier Läufen von Opus 5.6 und Sonnet 5.6, `gemini-4-carbon-low` vor `claude-opus-5-6` mit `medium`, sowie `gemini-4-neon-medium` vor `gemini-helium-high`). Alle Einzelwerte liegen im Benchmark-Repository unter `docs/analysis/frontier-2026-12-28/` (Läufe vom 18.12.2026 unter `docs/analysis/v2-2026-12/`).
[^11]: Im Spitzenlauf verteilen sich die 216 VEX-zu-VRB-Fälle auf 161 Formen von *sîn*/*wësen*, 35 von *haben* und 20 von *wërden*. Die 310 Hilfsverb-Formen (`VA*`) der acht Texte teilen sich nach der strengeren Regel A (jedes der 97 Partizipien II beansprucht die nächste Hilfsverb-Form) auf 216 Kopula/Vollverb, 90 echte Hilfsverben und 4 offene Fälle (nach der weiteren Regel B, also irgendein Partizip II im Satz, auf 189, 118 und 3, wobei beide Regeln bei 28 von 310 Fällen uneins sind). Entsprechend erreicht der Spitzenlauf unter Regel A 95,68 % und unter Regel B 95,32 %.
[^12]: Im Detail betreffen die 55 weiteren dokumentierten Richtlinienkonflikte im Spitzenlauf (`gemini-4-neon-medium`, Volltext): 19× *sant*/*S.* (`ADJA` im ReM vs. `NAM` im Prompt), 14× *niht*-Varianten (`NA` vs. `NEG`), 13 substantivierte Adjektive (`ADJS` vs. `NOM`) sowie 9 flektierte Infinitive nach *ze* (`NA` vs. `VRB`, unter 11 `NOM`-gegen-`VRB`-Fällen).
[^13]: In den *Idsteiner Sprüchen der Väter* (`M114`) annotiert das ReM im Spitzenlauf alle 21 betroffenen Demonstrativa vor Nomen als substituierendes Demonstrativum (`DDS`) und alle 10 `ADV`-gegen-`PRP`-Fälle als getrennt geschriebenen Pronominaladverb-Teil (`PAVAP`).
[^14]: Zur Unterscheidung zwischen isoliertem LLM und umgebender Tool-Schicht siehe [Asymmetric Amplification](https://dhcraft.org/excellence/blog/Asymmetric-Amplification/#understanding-llms--tooling-overview--ai--chatgpt--frontier-llm--llm--open-source--open-weights).
[^15]: Alle Rohmessungen der Claude-Code-Isolation, die Codex-Input-Tokenmessung über `codex exec --json` sowie die Dreifach-Sonden vom 18.12.2026 und 28.12.2026 sind in `docs/JOURNAL.md`, `docs/isolation-probe-2026-12-18.json` und `docs/isolation-probe-2026-12-28.json` dokumentiert. Im August 2026 waren es 25.782 LLM-Input-Tokens im Projektordner, 1.814 im leeren Verzeichnis mit `--tools "" --strict-mcp-config` und 2.602 mit `--disable-slash-commands`. Im Dezember 2026 lagen sie bei über 58.000 ohne Preset, 16.079 im leeren Verzeichnis ohne `--setting-sources ""` und 607 bis 769 mit vollem Preset.
[^16]: Zum Konzept des *Critical-Expert-in-the-Loop* siehe [Promptotyping mit Claude Sonnet 4](https://dhcraft.org/excellence/blog/Critical-Vibing-Claude-4).
[^17]: In den 187 Dissensfällen zwischen `gemini-4-carbon-low` und `gpt-6.3-astra` (Volltext) liegt Gemini 81-mal richtig, GPT 73-mal, und 33-mal verfehlen beide den Goldstandard (vor dem Parser-Fix noch 99 zu 55 bei 179 Dissensfällen). Bei `gemini-4-neon-medium` und `claude-fable-5-2` liegt Gemini in den 138 Dissensfällen 57-mal richtig, Claude 52-mal, und 29-mal verfehlen beide den Goldstandard.
[^18]: Beck, C. und Köllner, M. (2023). GHisBERT: Training BERT from scratch for lexical semantic investigations across historical German language stages. *Proceedings of LChange @ EMNLP 2023*, S. 33–45.
