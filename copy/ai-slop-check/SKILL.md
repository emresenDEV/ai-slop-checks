---
name: ai-slop-check
description: Review marketing copy for the patterns that make writing read as machine-made, then rewrite each flagged sentence. Use for landing pages, ads, emails, cold outreach, social posts, video scripts, sales pages, popups, and bios, or when someone asks to "de-AI" a draft, check it for AI slop, or make it sound less like ChatGPT. Not for analytical reports, where qualified language is accuracy rather than weakness.
---

# AI Slop Check

Check a draft against the patterns below, quote every sentence that trips one, and rewrite it. The goal is copy that sounds like a specific person who knows the subject.

## Workflow

Paths below assume Claude Code. In Codex, swap `~/.claude/skills` for `~/.codex/skills`.

1. **Run the checker first.** It catches the mechanical tells (em dashes, colons, arrows, echoes, staccato runs, buzzwords, rejected phrasings, raw counts next to "clients", plus the Wikipedia-sourced puffery, "-ing" tails, "serves as" phrasing, vague sources, chatbot disclaimers, formula wrap-ups, AI-vocabulary clusters, stiff words, even sentence rhythm, placeholders and chatbot citation artifacts, leftover Markdown, Title Case headings, and bold-label lists) so your read can go to the judgment calls.
   ```bash
   python3 ~/.claude/skills/ai-slop-check/scripts/check_tells.py draft.md      # .md, .html, or .txt
   python3 ~/.claude/skills/ai-slop-check/scripts/check_tells.py --text "paste copy"
   python3 ~/.claude/skills/ai-slop-check/scripts/check_tells.py draft.md --skip hedge   # regulated copy
   ```
   It prints line number, rule and the quoted sentence, and exits 1 when anything is flagged. Run `--list-rules` for the rule names. The colon and em-dash house rules are on by default; `--skip colon,em-dash` turns them off for a writer whose style allows them. A hit is a prompt to reread the sentence, not a verdict: a quoted headline, a real list intro, or a compliance-required hedge can stay. Never dodge a rule by hiding prose in code formatting.
2. **Read the draft yourself** against the patterns below. The checker can't judge whether a line escalates, whether a contrast is earned, or whether a claim is true.
3. **Rewrite** each flagged sentence (see How to report).
4. **Optional second pass by a different model family.** A model doesn't hear its own habits. For a draft Claude wrote:
   ```bash
   ~/.claude/skills/ai-slop-check/scripts/second_pass.sh draft.md > edited.md 2> notes.txt
   ```
   Use `WRITER=gpt` when ChatGPT or Codex drafted it, so Claude does the pass. If the rival CLI isn't installed the script prints the prompt plus draft and exits 127, so paste that into the other model's chat. Compare the result with the original for changed facts, lost links and invented proof before accepting anything.
5. **Run the Desklib detector** on long-form drafts (blog posts, sales pages, emails over a few paragraphs). It's an open-source model (desklib/ai-text-detector-v1.01, MIT; its model card says it led the RAID detection benchmark when submitted) that scores text from 0 (human) to 1 (AI) for the whole draft, each section, and each paragraph of 40+ words.
   ```bash
   ~/.claude/skills/ai-slop-check/scripts/detect_ai.sh draft.md         # .md, .html, or .txt
   ~/.claude/skills/ai-slop-check/scripts/detect_ai.sh --text "one paragraph"
   ~/.claude/skills/ai-slop-check/scripts/detect_ai.sh page.html --threshold 0.4
   ```
   First run builds a venv in `~/.local/share/ai-slop-check/desklib-venv` with uv and downloads the model (about 1.7 GB); after that it runs offline in about 15 seconds. On HTML it reads the `<article>` and skips the sources list, prompt boxes, code and figures. Exit 1 means the whole draft or a paragraph hit the threshold (default 0.5). Treat it as a weak signal: it has rated drafts a human editor rejected as slop as human-written too, so a low score never clears a draft. A flagged paragraph gets reread against the patterns and rewritten; when testing rewrites of one paragraph, score each variant with `--text` and keep the one that reads right and scores lowest. Report the whole-draft score and any flagged paragraph, never as proof of who wrote it.
6. **Rerun the checker** (and the detector, if you rewrote paragraphs) on the final copy, including right before staging. Report any flag you kept on purpose and why.

## Ground rules

- A pattern doesn't prove a person or a model wrote the text. Flag the sentence, explain the effect on the reader, and fix it. Don't invent an "AI score" yourself; the only score reported is the Desklib detector's, labeled as a weak signal.
- Keep the writer's facts, offer, and voice. Rewrite the flagged sentence only; don't rebuild the piece.
- Never add proof that isn't in the source material. If a claim needs a number, case, or testimonial the writer hasn't supplied, mark it as a question for them.
- Accuracy and compliance come first. Medical, legal, financial, and insurance claims keep whatever qualification their rules require. When a claim can't be made with confidence, cut the claim rather than hedge it.
- Nobody, human or detector, spots AI text reliably from style alone. Wikipedia's editors cite studies where untrained readers did about as well as chance and detectors carry real error rates. So report patterns and their effect on the reader, never a verdict on who wrote it.
- These are not signs of AI, so don't flag them on their own: polished grammar, a mix of casual and formal tones, plain or formal prose, a single transition word like "Additionally," or curly quotes (correct typography on a web page, even though Wikipedia treats them as a tell in wiki source). See references/wikipedia-signs-of-ai-writing.md.

## Structural patterns

**1. The parallel repetition stack (check this first).** The same word, phrase, or sentence skeleton repeated two or more times in a row for rhythm.
- "More leads. More calls. More revenue."
- "Same close rate. Same conversion. Different result."
- "No inspections. No appraisals. No banks."

Each line should add new information or move the argument forward. If two consecutive lines open with the same word or use the same structure, rewrite one so it escalates instead of echoing.

**2. The false contrast.** "It's not X. It's not Y. It's Z." or "This isn't a tool, it's a system." Wikipedia lists three more shapes of the same move: "not only X but also Y," "no X, no Y, just Z," and "Y rather than X" used to correct a point nobody made. If a contrast matters, show it with a real comparison or a short story.

**3. Three short sentences in a row.** "This works. It's proven. Here's why." Vary sentence length. A line break is a pacing device, not permission to fragment a thought.

**4. The rhetorical section opener.** "But what does that actually mean?" or "So, how does it work?" Move between sections with a statement.

**5. The "imagine" opener.** "Imagine waking up to a calendar full of booked calls." Open with a fact, a direct challenge, or a specific number.

**6. Rule-of-three padding.** A three-item list inside one sentence where the third item is filler added for rhythm ("faster, smarter, and more effective"). Every item must carry new information; if the third adds nothing, cut the list to two. The checker can't judge this one, so read for it.

**7. The one-word question answered on the spot.** "The result? Twice the calls." It's the rhetorical opener at sentence scale. State the result directly. The checker flags it under `rhetorical`.

**8. "Here's" openers.** "Here's why that matters," "Here's the deal," "Here's what happened." Say the thing instead of announcing it.

**9. "That's the real X" closers.** A closing line that crowns the point as the "real" one ("That's the real cost"). End on the specific fact.

Patterns 10 to 16 come from Wikipedia's field guide to AI writing (see references/wikipedia-signs-of-ai-writing.md). Its core finding: a model swaps specific, unusual facts for generic, important-sounding ones, so the subject gets vaguer and more inflated at the same time. Every fix below goes the other way, back to the specific fact.

**10. Significance inflation.** Telling the reader something matters instead of showing why: "stands as a testament to," "plays a pivotal role," "marks a shift," "setting the stage for," "reflects broader trends," "has sparked conversations about." Replace it with the fact that makes it matter ("the second location doubled weekend covers"), or cut it. Checker rule `puffery`.

**11. The "-ing" tail.** A comma, then a participle phrase that comments on the sentence: "...rebuilt the menu page, highlighting the team's commitment to fresh ingredients." The tail adds an opinion nobody sourced. Cut it, or turn it into its own sentence with a fact. Checker rule `ing-tail`.

**12. Dodging "is" and "has."** "Serves as," "stands as," "functions as," "boasts," and "features" where "is" or "has" says the same thing. "The shop boasts three ovens" is "The shop has three ovens." Checker rule `copula` (it skips "features" and "offers," which are often fine in sales copy, so read for those).

**13. Vague connection.** "Associated with," "connected to," or "in connection with" where the real relationship is known: "The founder was associated with the bakery" when they opened it. Name the relationship.

**14. Vague sources and inflated consensus.** "Experts say," "studies show," "industry reports," "many owners agree," "featured in numerous outlets," or one source presented as a consensus. Name the source, or cut the claim (see Proof). Checker rule `vague-source`.

**15. Formula wrap-ups and disclaimers.** Paragraphs that end by restating themselves ("In summary," "In conclusion," "Overall,"), the "Despite these challenges, X continues to thrive" closer, and chatbot hedges about sources ("based on available information," "while details are limited," "should not be confused with," "should be treated as X rather than Y"). End on the last real fact; state what you know or cut the line. Checker rules `wrap-up` and `disclaimer`.

**16. Elegant variation.** Cycling synonyms for one thing so no word repeats: the audit, the assessment, the review, the evaluation. Readers assume different words mean different things. Pick the plain term and repeat it. The checker can't see this one, so read for it.

## Filler transitions

Cut or replace: "Let's dive in," "Here's the thing," "At the end of the day," "In today's fast-paced digital world," "Whether you're a [X] or a [Y]," "More on that later," "But wait, there's more," "As the world continues to evolve," "In today's ever-changing landscape," "No fluff," "Shouting into the void."

**Reveal and honesty interjections.** Stock lines that promise a hidden truth ("Here's what nobody tells you"), honesty markers ("And honestly," "To be honest," "Truth is"), and realization setups ("Then I realized," "That's when it hit me"). Make the claim and let the proof carry it. This targets the stock phrasing, not a hook that withholds a specific answer ("the SEO tool you're not using, but should be").

**Leaked assistant phrasing.** "As an AI language model," "Certainly!," "Great question," "I hope this helps," "You're absolutely right," "Of course!," "Would you like me to...," "Let me know if...," "Is there anything else," knowledge-cutoff lines ("as of my last update"), and refusals ("I can't provide X, but I can..."). Search anything that came out of a chat tool for these.

## Hedging (persuasive copy only)

Persuasive copy carries conviction. Cut "might," "could potentially," "in many cases," "often," and "usually," then back the statement with specific proof: not "this could potentially double your leads" but the real result you can show. If there's no proof, cut the claim. This rule doesn't apply to reports, audits, or regulated claims (see Ground rules).

## Rejected phrasings

Patterns a reader flagged as "I would never say this." Treat each as a pattern, not a phrase.

- **Pedantic qualifier.** "...in the way the word suggests." Say the plain claim.
- **"It's easy" reassurance.** "That's the whole job," "only takes about fifteen minutes." State a time once, flatly, with no "only" or "that's all."
- **Denial nobody raised.** "...and laziness has nothing to do with it." Cut it.
- **Announcing what's coming.** "I want to show you," "hiding in plain sight," "the posts below." Show the thing.
- **"It's simple" framing.** Give the step; never call it simple.
- **Vague referents and invented labels.** "Connect the two," "the lightweight version." Name the actual thing.
- **Folksy justification.** "The boring way," "which is exactly why."
- **Lesson-learned setup.** "I learned why X matters." Tell what happened.
- **Coaching voice and fake precision.** "You're the only one who knows," "in ten seconds," "upgrade what comes back." Say what the reader gets.
- **Reference the reader can't follow yet.** Pointing at a section or level the reader hasn't reached. Name the task instead.

## Buzzwords

Replace with what actually happens: delve, seamless, unlock, unleash, elevate, leverage, robust, empower, streamline, game-changing, revolutionize, transformative, tapestry, testament to, unparalleled, supercharge, effortless, cutting-edge, world-class, holistic, synergy, journey, realm, landscape, embark, curated, pivotal, foster, quietly, grounded, and navigate used as a metaphor. Title templates count too: "From X to Y" and "Master X in N days." Each is fine when it's the literal, plainest choice (a real price range from $500 to $900), so a hit means review the sentence and rewrite it, not swap in a synonym.

**AI vocabulary clusters (Wikipedia).** Wikipedia tracks words chatbots overuse, and the list shifts by model era: additionally, align with, boasts, bolstered, crucial, emphasizing, enduring, enhance, fostering, garner, highlight, interplay, intricate, pivotal, showcase, testament, underscore, valuable, vibrant, and more recently multifaceted, dependable, and prioritize. One of these is a coincidence; two or more in the same block is one of the strongest tells. The checker flags a block with two or more (`ai-vocab`). Take the list literally: a synonym of a listed word isn't suspect.

**Stiff words.** "Utilize," "commence," "endeavor," "facilitate," "relocate," "attempt to." Wikipedia found people write "use," "start," "try," "help," "move" far more often. Checker rule `stiff-word`.

## Proof

Any number sitting next to clients, customers, leads or calls needs a source the writer supplied. Multipliers and percentages are fine when they're real; raw client or lead counts don't go in public copy.

## Formatting

- No emoji unless the platform expects them, and never in sales pages, scripts, or email.
- No arrows (→ or any arrow glyph) in CTAs, buttons, link text or "Read more" links.
- Almost no exclamation points. Urgency comes from the offer and the proof.
- No five- or six-sentence paragraph blocks in long-form copy.
- Optional house rule: no colons except to introduce a bulleted or numbered list underneath, including in headings and titles. A setup-then-payoff colon reads as a formula. Join the halves into one sentence rather than splitting them into two.
- Optional house rule: no em dashes. Use commas, colons, or periods. Turn it off if your style allows them.
- Watch the side effect of the dash and colon bans. Wikipedia notes that newer models, once dashes are banned, fall into commas, periods, and sentences that all run 8 to 20 words, which becomes its own tell (its source for this is weak). Vary sentence length and structure, not punctuation. The checker flags four or more even-length sentences in a paragraph (`uniform`, weak signal).
- Headings in sentence case, not Title Case (`title-case`). No emoji at the start of headings or list items.
- No runs of bold-label list items ("- **Speed:** pages load fast") in copy meant for readers (`inline-header`), and no bold scattered through prose for emphasis.
- No Markdown left in HTML or plain-text copy: asterisks, "##" headings, "[text](url)" links, code fences (`markdown`, checked on .html and .txt files).
- No unfilled template text or chatbot citation artifacts: "[Your Name]," "INSERT_URL," "example.com/..." links, "oaicite," "contentReference," "turn0search0," or "utm_source=chatgpt.com" on a pasted link (`placeholder`). These prove copy came out of a chat tool unedited, so fix them before anything else.

## Write like a person (Wikipedia's signs of human writing)

When you rewrite a flagged sentence, these are the moves Wikipedia's editors found more often in human writing than in AI text:
- Plain "is" and "has" sentences ("There is one form," "The page has three steps").
- Plain verbs over stiff ones: wrote, used, moved, tried, started.
- Definite statements when they're true and you can show it: "the only clinic in Brookline that," "the first audit to."
- The one specific, unusual fact instead of a generic compliment.
- The same word for the same thing every time (see pattern 16).

One finding doesn't carry over: humans use more qualifiers ("very," "perhaps," "tends to"), but persuasive copy still follows the Hedging rule above. Keep qualifiers in reports and regulated claims, where they're accuracy.

## How to report

For each hit, give:
1. The pattern number or name.
2. The exact sentence, quoted.
3. One line on why it weakens the copy for the reader.
4. A rewrite that keeps the meaning.

Then reread the full draft once more, because rewrites can create new repetition. End with a count of hits by pattern so the writer can see their habits.
