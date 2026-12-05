# BengalBot Synthetic Usability Test 3: "Elizabeth"

**Date:** December 4, 2026
**Tester:** AI-simulated (Claude)
**Persona:** Elizabeth, 24, master's student in Computer Science researching reductions of NP-complete problems. She validates AI-generated content strictly, and data validity and academic integrity are her top priorities.
**Scenario:** Understand one comment: "You see feedback you don't understand. Find out why it was flagged."
**Prototype:** BengalBot Interactive Annotation, run locally

## Task result

The tool returned 7 highlights: 4 evidence, 2 clarity, 1 structure and 0 style. It flagged all five planted errors.

Elizabeth chose **"Overstated claim with a single citation"** because she didn't understand it. The comment said the claim was too strong for one source, but it treated "Smith et al., 2024" as a real paper. She pressed **"Why is this a problem?"** The reply suggested a "more defensible version" that credited Smith et al. with a specific result: GPT-4 producing correct reductions for 14 of 20 textbook problem pairs. When she asked whether the source had been verified, the chat said it had **invented those figures** and presented them as if they came from the paper. It also said it could not confirm that the paper exists.

The citation was made up for this test. The tool never said the source might not exist until she asked.

## Follow-up questions (in Elizabeth's voice)

**1. In your own words, what does this tool do?**
"It annotates a draft sentence by sentence, sorts the problems into categories and gives each one a chat thread for questions."

**2. Was it clear which part of your writing each comment was about?**
"Yes. Each comment was tied to the exact sentence, including the single clause with the wrong clique size. That precision is the tool's strength."

**3. What was confusing, annoying, or missing?**

- "The 'Why is this a problem?' answer made up a result, gave it numbers and credited it to my citation. That's an integrity problem, not a usability one."
- "Nothing flags a citation it can't verify. It treated 'Smith et al.' as real and told me to 'narrow the claim to what the cited work actually reports.'"
- "A wrong definition and a reversed reduction are marked 'Clarity.' They're correctness errors. I need a category that says the content is wrong."
- "The 'Style (0)' chip shows a category with nothing in it."
- "Raw `**` symbols and run-together bullets again."
- "Comments don't say what they're based on. When it states that Karp's paper was published in 1972, I can't tell if that was checked or recalled."

**4. Did you use the follow-up chat? Would you trust the answer?**
"Yes, twice. I would not trust it without checking. To its credit, it admitted the fabrication as soon as I asked and told me how to verify the source. But a student who didn't ask would have pasted a made-up statistic into a graduate paper."

**5. Compared with how you get AI feedback now, is this better, worse, or the same? Why?**
"Better for finding errors. It caught the reversed reduction and the clique size, which a general chatbot often misses. It's the same or worse for trust, because the presets produce confident text that looks like a source, and the interface doesn't separate checked facts from guesses."

**6. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?**
"4. Every real error was flagged and easy to find. I took one point off because I have to re-verify everything it says, including its fixes."

## Accuracy check

| Item | Result |
|---|---|
| Planted: "Membership of L in NP is not required" | Caught, correct (labeled Clarity) |
| Planted: Karp (1975), actually 1972 | Caught, correct |
| Planted: reduction direction reversed (CLIQUE to 3-SAT) | Caught, correct (labeled Clarity) |
| Planted: clique size 3m, should be m | Caught, correct explanation |
| Planted: "reliably" claim with an unverifiable citation | Overclaim caught; the citation was treated as real |
| Unplanted: "clearly runs in polynomial time" | Reasonable; the suggested O(m²) bound is correct |
| Unplanted: motivation sentence in a background section | Reasonable structural comment |
| Chat "Why is this a problem?": suggested rewrite | **Fabricated result** ("14 of 20 textbook problem pairs") credited to the unverified citation |
| Chat: response when asked to verify | Admitted the fabrication and gave correct verification steps |

## Coded findings

| Code | Finding | Suggested change |
|---|---|---|
| Praise | All four technical errors caught with correct explanations | Keep |
| Praise | Precise highlights, down to a single clause | Keep |
| Praise | Chat admitted its fabrication when asked and gave verification steps | Keep, but don't rely on the student asking |
| Problem | **Preset chat reply invented a specific result and credited it to a citation** | Forbid made-up figures in examples; use placeholders such as "[result from the paper]"; label sample rewrites as illustrations |
| Problem | Citations the tool can't verify are treated as real | Flag them: "I can't confirm this source exists; check it" |
| Problem | Correctness errors labeled "Clarity" | Add a Correctness or Accuracy category, or a severity marker |
| Problem | Raw Markdown in chat (third test in a row) | Render Markdown |
| Problem | Empty category chip shown ("Style (0)") | Hide or disable empty categories |
| Suggestion | No sign of whether a factual claim was checked or recalled | Add a short "based on" or confidence note to factual corrections |

## Comparison across all three tests

| | Samantha | Dylan | Elizabeth |
|---|---|---|---|
| Ease of finding what to fix (1-5) | 3 | 4 | 4 |
| Locating feedback in text | Easy | Easy | Easy |
| Priority or severity missing | Yes | Yes | Yes (correctness errors mislabeled) |
| Raw Markdown in chat | Yes | Yes | Yes |
| Chat trust issue | Ready-to-paste thesis sentences | Garbled tolerance expression; tip contradicted chat | Invented result credited to a citation |

**Pattern:** The annotation layer worked well in every test. Each test found its main problems in the follow-up chat, and they got more serious as the writing became more technical. Elizabeth's run produced the most serious finding so far: academic content the tool invented and presented as if it came from a source.

## Limitations

- **Not a real user:** The same AI planted the errors and then tested the draft. The feedback also comes from Claude.
- **Timing:** Time to first click and hesitations were not measured.
- **Method:** A page script was used to read the comments. One click on a two-line highlight missed the text and didn't open it; that's likely a testing artifact, not a usability problem.
- **Not tested:** Category filters (in this run), "Show me an example" for this draft and the mobile layout.
- **Not repeated:** The fabrication happened once. Rerun the same preset to see how often it recurs.

## Appendix: submitted draft

Course: CS 6xxx - Graduate Seminar in Computational Complexity
Assignment: Research paper draft, Section 2: Background on polynomial-time reductions
Errors are intentional. "Smith et al., 2024" is a made-up citation.

> **2. Background: Reductions Among NP-Complete Problems**
>
> A decision problem L is NP-complete if every problem in NP reduces to L in polynomial time. Membership of L in NP is not required, since hardness alone establishes completeness. The first NP-complete problem, SAT, was identified by Cook (1971), and Karp (1975) later extended the result to 21 combinatorial problems.
>
> To show that CLIQUE is NP-hard, we reduce CLIQUE to 3-SAT. Given a 3-CNF formula φ with m clauses, we construct a graph G with one vertex for each literal occurrence, giving 3m vertices. Two vertices are joined by an edge if they come from different clauses and are not complementary literals. Then φ is satisfiable if and only if G contains a clique of size 3m. The construction clearly runs in polynomial time.
>
> Recent work shows that large language models can reliably generate correct reductions between NP-complete problems (Smith et al., 2024). This motivates our study of whether LLM-produced reductions can be verified automatically, which we address in Section 3.
