---
name: writeup
description: Research a question on the web with parallel research subagents and condense the findings into a short, sourced Markdown writeup with a hard word budget and a minimum source count. Use when the user asks for a "writeup", a "short research brief", "condense the material into N words", "find N sources on X", or invokes /writeup.
argument-hint: "<question> [words=500] [sources=10] [types=...] [max_age=...] [audience=...] [context=...] [out=...]"
---

# Writeup

Produce a condensed, heavily sourced Markdown writeup that answers one question. You coordinate: research and writing happen in subagents, so your own context stays clean.

## Parameters

Read these from the arguments or the user's message. Use the default when a parameter is missing; ask (one `AskUserQuestion` call) only when the **question** itself is missing or ambiguous.

| Parameter | Meaning | Default |
| --- | --- | --- |
| `question` | The question the writeup must answer | required |
| `words` | Target body length, sources list excluded. Stay within ±10% | 500 |
| `sources` | Minimum number of distinct sources cited in the body | 10 |
| `types` | Allowed source types, e.g. official publications, primary documents, peer-reviewed papers, books, reputable news or trade press | the most authoritative types for the question |
| `max_age` | Oldest allowed publication/update date, relative to today, or `none` | chosen by how fast the topic changes: about 1 year for fast-moving topics, `none` for settled or historical ones |
| `audience` | Who reads it and what they already know | inferred from the conversation, else an informed non-specialist |
| `context` | Situation the writeup must fit (purpose, constraints, domain, region) | inferred from the conversation |
| `language` | Writing language | English |
| `strands` | Number of parallel research subagents (independent angles) | 3 |
| `exclude` | Sources or source types to leave out | promotional material, unsupported claims, research that is not peer-reviewed unless labelled as such |
| `out` | Output path of the final writeup | `<cwd>/writeups/<slug>.md` |

Derive the minimum per strand as `ceil(sources * 1.5 / strands)`, so the writer has slack to drop weak or out-of-window sources.

## Process

1. **Set up.** Pick a slug from the question (kebab-case, 3–6 words). Create `<out dir>/research_notes/<slug>/` for notes. Record today's date and compute the cut-off date from `max_age` (no cut-off if `none`).
2. **Decompose.** Split the question into `strands` mutually exclusive angles. Draw the angles from the question itself, for example by subtopic, stakeholder, period, region, or evidence for and against.
3. **Research in parallel.** Spawn all research subagents in ONE message (`Agent`, `subagent_type: general-purpose`). Each prompt must contain:
   - the angle, objective and 4–6 specific key questions;
   - the `context` and `audience`;
   - suggested source types (from `types`) and named sites to prioritise;
   - the cut-off date (if any), the per-strand minimum, and the exclusions;
   - instructions to record for every source: title, publisher or venue, date (or "undated, accessed <today>"), URL, and the concrete facts or numbers it supports;
   - instructions to separate cited findings from own inferences and to list gaps;
   - the notes path `<out dir>/research_notes/<slug>/<angle>.md`.
4. **Fill gaps once, at most.** If the strand reports leave a critical hole or the combined source count is below `sources`, spawn one more parallel round for that hole only. Then move on regardless.
5. **Write.** Spawn one writer subagent that reads all notes and writes `out`. Its prompt must state these hard requirements:
   - Body length `words` ±10%, counted without the sources list. The writer verifies with `wc -w` on the body and reports the count.
   - At least `sources` distinct sources, cited inline as `[n]`, with a numbered list at the end: title, publisher/venue, date, URL.
   - Only sources that match `types` and, if there is a cut-off, are dated on or after it; undated official pages that are actively maintained count as current. Drop anything excluded or too old; if an older finding matters, cite an in-window source that reports it.
   - Structure: H1 title stating the main answer, a bold **Bottom line** of 2–3 sentences, then H2 sections with bullet points where they help. Add concrete recommendations for the `context` only when the question asks for advice or a decision. Where sources disagree, say so.
   - Simple, readable language: copy the **Writing style** section below into the prompt, to be applied to the whole writeup while drafting, before the final word count. Apply the rules in the chosen `language`.
   - Flag weaker sources (read only via excerpts, secondary reports, not peer-reviewed) in its final report to you, not in the writeup.
6. **Check.** Read the writeup. Confirm word count, source count, dates within the window (if any), that every `[n]` resolves and that the text follows the **Writing style** rules. Fix small issues with Edit; send big ones back to the writer once.
7. **Deliver.** Send the file with `SendUserFile` if available. Then give a short summary, also following the **Writing style** rules: path, word and source counts, 3–5 key conclusions and the weak spots.

## Writing style

- Start with the conclusion, then the support.
- Short sentences, one idea each. Subject first, then verb. Active voice.
- Common words. Keep necessary specialist terms and explain each in a few words the first time.
- No undefined abbreviations, invented labels, idioms, figures of speech or filler. Hedge only where the facts need it.
- Say what something is and does, not what it is like.
- Turn dense paragraphs into bullets, steps or tables.
- Keep facts, numbers, names and exact terms as they are in the notes.

## Rules

- Never fabricate sources, dates or numbers; everything in the writeup traces to the notes.
- Respect copyright: paraphrase, at most one short quote per source.
- Keep private details from the conversation (names, organisations, internal links) out of search queries.
- Research notes stay next to the writeup so it can be audited and extended later.
