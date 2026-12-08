# CCSE answer sources: the official source behind every CCSE answer (CiviqPass open data)

**CiviqPass is an independent practice service, not affiliated with the Instituto Cervantes or any public body.**

For each of the 276 numbered questions of the CCSE exam (Prueba de conocimientos constitucionales y socioculturales de España, required for Spanish nationality), this file gives the primary source that justifies the correct answer: the article of the Spanish Constitution or law in the BOE (178 rows), or the ministry, Congreso, IGN, INE, DGT or Agencia Tributaria page (98 rows), with a short explanation in Spanish, English, French and Arabic.

The question and answer texts themselves are **not** in this dataset: they belong to the Instituto Cervantes. Use the `ccse_no` (the official question number, e.g. 1001) to match a row to the official manual or to the practice pages linked on each row.

## File

`ccse-answer-sources.csv` (same rows in `ccse-answer-sources.json`), one row per question:

| Column | Content |
|---|---|
| `ccse_no` | Official question number (1001-5xxx) |
| `tarea`, `tarea_es` | Exam task 1-5 and its name |
| `explanation_es/en/fr/ar` | Why the answer is right, in one or two sentences (written by CiviqPass with AI from the cited source, then checked against it) |
| `source_label`, `source_url` | The official page or law that settles the answer |
| `source_article` | Article of the law, where the source is a law |
| `source_text` | The paragraph of the law as published in the BOE (laws are not subject to copyright, art. 13 Ley de Propiedad Intelectual); empty for non-legal sources |
| `source_sentence` | The one sentence of the source the answer rests on |
| `answer_may_change` | `yes` for 16 answers that depend on a current fact (a person in office, a figure) and must be re-checked |
| `practice_page_es/en/fr` | CiviqPass page with the questions of that task and their answers |
| `question_page` | CiviqPass page for this single question, where one exists (26 rows) |
| `sources_read_on` | Date the sources were read (22 Oct 2026) |
| `ai_note` | "Explanation written with AI from the official source cited on this row." |

## Use it

- Check a CCSE answer against the law before you learn it.
- Build a study tool, a chatbot answer or a lesson that cites the official source instead of a forum.
- Found an error or an answer that changed? Write to support@civiqpass.com with the `ccse_no`.

Practice the CCSE free (Spanish, English, French or Arabic explanations): https://civiqpass.com

Take a free 25-question CCSE mock exam, no account: https://civiqpass.com/es/simulacro-ccse-gratis?utm_source=github&utm_medium=referral&utm_campaign=hero_links_202612&utm_content=gh_ccse_sources

## Licence and citation

The explanations and the source mapping are CC BY 4.0: name CiviqPass and link https://civiqpass.com. Law texts in `source_text` are public (art. 13 LPI); short sentences from other official pages are quoted with their source URL on the same row.

Contact: support@civiqpass.com
