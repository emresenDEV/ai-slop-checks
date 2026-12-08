# Wikipedia: Signs of AI writing (summary for copy review)

Source: Wikipedia contributors, "Wikipedia:Signs of AI writing," https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing, retrieved 2026-12-06. Text on Wikipedia is licensed CC BY-SA 4.0. This file is a paraphrased summary for reviewing marketing copy. The page's short "words to watch" lists are repeated as lists, and the long examples are left out. Reread the live page before quoting it, since editors update it often.

## What the page is

It's a field guide written by Wikipedia editors (WikiProject AI Cleanup) to spot undisclosed chatbot text in articles, drafts, and talk pages. The editors call it descriptive, not prescriptive: observations of what chatbot text tends to look like, not style rules. Several signs are specific to encyclopedia articles and don't carry over to sales copy (see "What doesn't apply" below).

The underlying idea: a language model drifts toward the most statistically common wording. Specific, unusual facts get swapped for generic, important-sounding ones, so the subject gets vaguer and more inflated at the same time.

## Caveats the page leads with

- Detectors (GPTZero, Pangram, and others) beat chance but carry real error rates, and paraphrasing or formatting changes fool them.
- People are bad at this too. Studies the page cites found untrained readers near chance; heavy chatbot users did much better.
- Human writing is drifting toward chatbot wording, so a pattern alone never proves authorship.

## Content signs

| Sign | What it looks like | Skill rule |
|---|---|---|
| Undue emphasis on significance, legacy, broader trends | stands/serves as, is a testament or reminder, a pivotal/crucial/vital/key role or moment, underscores its importance, reflects broader, setting the stage for, marks a shift, key turning point, evolving landscape, indelible mark, deeply rooted | pattern 10, `puffery` |
| Claims a topic "shaped discussions" | has shaped conversations/debate about | `puffery` |
| Undue emphasis on notability and media coverage | independent coverage, featured/profiled in, trade publications, maintains an active social media presence | pattern 14, `vague-source` |
| Superficial analysis via "-ing" tails | ..., highlighting/underscoring/emphasizing/ensuring/reflecting/fostering/enhancing/showcasing ... | pattern 11, `ing-tail` |
| Vague connection | associated with, connected to, in connection with (instead of the real relationship) | pattern 13, read for it |
| Vague attributions and inflated consensus | industry reports, experts argue, observers have cited, several sources (when one is cited) | pattern 14, `vague-source` |
| Outline-like "challenges and future prospects" conclusion | Despite its..., faces challenges; Despite these challenges; Future outlook | pattern 15, `wrap-up` |
| "Awards and recognition" and other "X and Y" section headers | | read for it |

## Language and grammar signs

- **AI vocabulary density.** Words chatbots overuse, by era. 2023 to mid-2024: additionally, boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate, interplay, key, landscape, meticulously, pivotal, underscore, tapestry, testament, valuable, vibrant. Mid-2024 to mid-2025: align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant. Mid-2025 on: emphasizing, enhance, highlighting, showcasing. The newest list (multifaceted, dependable, prioritize, leverage, quietly, and others) is tagged as weakly sourced on the page. One or two of these words can be coincidence; many in one passage is among the strongest tells. Take the list literally, since synonyms aren't implicated. Skill rule `ai-vocab` (two or more distinct words in one block).
- **Avoiding "is" and "has."** serves as, stands as, marks, functions as, represents, boasts, features, offers, refers to. Skill pattern 12, `copula`.
- **Negative parallelisms.** "Not just X, but also Y," "It's not X, it's Y," "No X, no Y, just Z," and the reversed "Y rather than X." Skill pattern 2, `contrast`.
- **Rule of three.** Adjective triplets and three-phrase lists that make a thin point look complete. Skill pattern 6.
- **Lists or broad titles treated as proper nouns** in an article's first line. Wikipedia-specific.

## Style signs

- Title Case headings instead of sentence case (`title-case`).
- Boldface scattered through prose, sometimes as literal asterisks.
- Inline-header vertical lists ("- **Label:** text") (`inline-header`).
- Wrong heading levels, emoji at the start of headings or list items (`emoji`).
- Curly quotes and apostrophes. A sign in wiki source, where editors type straight quotes, but normal typography on a website. Not flagged.

## Text meant for the chat user

- Collaborative leftovers: "I hope this helps," "Of course!," "Certainly!," "You're absolutely right!," "Would you like...," "is there anything else," "let me know," "here is a...". Skill `assistant`.
- Hedging disclaimers about sources: "while specific details are limited," "not widely documented," "based on available information," "in the provided sources," "should be treated as X rather than Y," "does not by itself establish," "should not be confused with." Also speculation that a person "maintains a low profile." Skill pattern 15, `disclaimer`.
- Placeholders left in: Mad Libs style blanks, placeholder dates (2025-xx-xx), INSERT_SOURCE_URL, example.com subpage links. Skill `placeholder`.

## Markup and citation artifacts

- Markdown in a place that doesn't use it (asterisks for bold, "#" headings, "---" dividers, [text](url) links, code fences). Skill `markdown` for .html and .txt input.
- Chatbot citation internals exposed to the reader, such as ChatGPT's "contentReference[oaicite:1]" or "turn0search0." Unambiguous. Skill `placeholder`.
- "utm_source=chatgpt.com" (or another chatbot) on pasted links. Skill `placeholder`.
- Broken or invented links, invalid DOIs and ISBNs, DOIs that resolve to unrelated papers, and book citations with no page number. Check any source a draft cites before publishing.

## Historical signs (older models, still seen)

- Promotional, travel-guide tone: boasts a, vibrant, rich, profound, showcasing, commitment to, nestled, in the heart of, groundbreaking, renowned, diverse array. Less common in newer output unless the user asks for it.
- Knowledge-cutoff lines ("as of my last update"). Skill `assistant`.
- Section summaries: "In summary," "In conclusion," "Overall," and closing restatements. Skill `wrap-up`.
- Refusals ("as an AI language model," "I can't X, but I can..."). Skill `assistant`.
- Em dash overuse, often spaced and used for punched-up emphasis. The page notes newer models now avoid dashes, and the result (commas, periods, and sentences that all run 8 to 20 words) is becoming its own sign, though it tags that claim as needing a source. Skill `em-dash` and `uniform`.
- Abrupt cut-offs, outdated access dates in citations.
- Elegant variation: a repetition penalty makes older models cycle synonyms for one subject. Skill pattern 16.

## Signs of human writing

- Text that predates ChatGPT's launch (November 30, 2022).
- A writer who can explain their own choices and mistakes.
- Syntax found more often in human Wikipedia text than in AI text:
  - simple "is" and "has" phrases ("there is a," "it has a")
  - plain words over stiff synonyms: wrote (not authored), moved (not relocated), used (not utilized), tried (not attempted), died (not passed away)
  - superlative or definite statements: one of the best, is the only, was the first
  - qualifiers and intensifiers: very, perhaps, tends to
  - wordy constructions: as a result of, in order to, all of the, the fact that

For marketing copy, the skill keeps the first three as rewrite moves. Qualifiers stay out of persuasive copy (house Hedging rule) but stay in reports and regulated claims.

## Ineffective indicators (don't flag these alone)

Perfect grammar; a mix of casual and formal registers; "bland" or "robotic" prose; "fancy" or academic prose in general; a single transition word ("Additionally," "Notably"); missing citations; odd but non-chatbot formatting glitches. Some of these point the other way.

## What doesn't apply to marketing copy

Wikipedia-only signs (edit summaries, Articles for Creation submission statements, pre-declined review templates, talk-page comments, invalid wikitext, category errors, notability arguments) don't carry over. Promotional tone is the point of sales copy, so the skill flags the inflated stock phrasing, not selling itself.
