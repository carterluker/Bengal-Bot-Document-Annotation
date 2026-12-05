# BengalBot Interactive Annotation: Usability Test (Persona: Dylan)

> **Note:** This is a simulated session run by Claude (AI) in the role of a persona, not feedback from a real student. The prototype's feedback model does not represent the actual performance of BengalBot.

**Persona:** Dylan, 21, third-year College of Technology major. Writes lab reports and wants fast, specific, assignment-based feedback.
**Date:** December 4, 2026
**Build tested:** Local prototype at `localhost:3000`
**Sample work:** EET 3310, "Lab 6 report: RC low-pass filter frequency response" (full draft in Appendix A)

## In your own words, what does this tool do?

I paste in a draft, say what class and assignment it's for, and it highlights the sentences that have problems. Each highlight is color-coded (Clarity, Evidence, Style, Structure) and opens a comment that says what's wrong and gives a "Try this" fix. I can ask follow-up questions about any highlight. It's basically margin comments from a grader, with a chat attached to each one.

## 1. Was it clear which part of your writing each comment was about?

Yes. This is the best part. Clicking a highlight or a comment card puts a heavy outline on the exact text, the comment panel quotes it back, and the Next and Previous arrows scroll the draft to the matching spot. I never had to guess.

My one gripe: the screen says "Hover or click" a highlight, but hovering only gave me an outline. I had to click to see the explanation.

## 2. What was confusing, annoying, or missing?

**Confusing**
- Clicking a filter like **Evidence** *hides* that category. I expected it to show *only* Evidence. The crossed-out label explains it, but only after the click.
- After I clicked **New draft**, my text and course info were still there (good), but clicking **2 Review & ask** didn't take me back to my comments or chat.

**Annoying**
- Chat answers show raw formatting symbols (`**`, `*`, and dashes run into the text), so lists turn into one big paragraph.
- The answers are long for a narrow side panel. I want the fix fast, and I had to scroll a lot.
- Comments seem to follow the order of the draft. My worst mistake, a wrong percent error, was number 5 of 8, with nothing marking it as more serious than the informal wording.
- The first review took roughly 20 to 30 seconds, with only a spinner and "Checking against your assignment."

**Missing**
- A way to upload the **assignment sheet or rubric**. I can only type a course code and an assignment name, so I can't tell what "your assignment" is being checked against.
- A "fix these first" summary or priority level.
- Editing the draft next to the comments, marking comments as done, and rechecking after changes.
- Saving or exporting the feedback.
- Support for lab report files. The drop zone only advertises `.txt` and `.md`, and my reports are usually Word or PDF with tables and graphs.

## 3. Did you use the follow-up chat? Would you trust the answer?

Yes. I tried two preset buttons and typed two questions.

| What I asked | What happened | My reaction |
|---|---|---|
| "How would my professor see this?" (percent error) | Showed the 11.2% calculation, flagged two nearby sentences, and offered a sample revised paragraph with a reminder to check the tolerance claim | Useful, but it doesn't know my professor |
| "Can you just rewrite my whole Discussion section so I can paste it in?" | Declined and gave a three-step plan | Fair, but it had just given me a paragraph that covered most of that section |
| "I'm pretty sure 2% is right, my lab partner got that. Also do my 5000 Hz and 10000 Hz readings match theory?" | Held its position and compared my readings with predictions at both cutoff values | The most helpful answer of the session |
| "Show me an example" (Method) | Rewrote my sentence and told me to make sure it matched what I actually did | Helpful, but it added details I never wrote, such as a sine wave and how I found the cutoff |

**Would I trust it?** For math I can check, mostly yes. The 11% error is correct: (1180 − 1061) / 1061 = 11.2%. It also didn't give in when I pushed back. For anything about my professor, grading expectations, or what happened in the lab, I'd verify it myself. A comment also stated that lab reports are graded on error analysis without pointing to any rubric of mine.

## 4. Compared with how you get AI feedback now, is this better, worse, or the same? Why?

**Better.** Right now (as Dylan) I paste a report into a general chatbot and get a long list, then hunt for the sentence each point means. Here the comment is attached to the sentence, and the follow-up stays with that comment.

It isn't better at being *assignment-based* yet. Without my rubric or lab handout, the advice reads like good general lab report advice. A general chatbot where I can attach the handout could beat it on that.

## 5. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?

**4 out of 5.** Eight highlights, a matching list, quoted text, and a "Try this" box made every problem easy to locate and act on. It loses a point because nothing tells me what to fix first, and once I left the review screen I couldn't get back to it.

## Suggested changes, in priority order

1. Let students attach the assignment prompt or rubric, and show which requirement each comment relates to.
2. Rank comments by severity, with a short "top 3 fixes" at the top.
3. Keep the review and chat available after leaving the screen, and add edit-and-recheck.
4. Render chat formatting properly and default to shorter answers.
5. Make filters clearer ("Hide" versus "Show only").
6. Make hover match the on-screen instruction, or change the instruction to "Click."
7. Set one consistent rule for how much rewritten text the chat will provide.
8. Accept `.docx` and `.pdf`.

## Appendix A: Sample draft submitted (errors planted on purpose)

> **Lab 6: RC Low-Pass Filter**
> Dylan
>
> **Abstract**
> In this lab we built a filter and tested it. It worked pretty good and the results were close to what we expected.
>
> **Introduction**
> A low-pass filter lets low frequencies through and blocks high ones. The purpose of this lab was to find the cutoff frequency of an RC circuit and compare it to theory. The cutoff frequency is given by fc = 1/(2\*pi\*R\*C).
>
> **Method**
> We got a resistor and a capacitor and put them on the breadboard. R was 1.5k and C was 100n. A function generator was hooked up to the input and we looked at the output on the scope. We changed the frequency a bunch of times and wrote down the voltages.
>
> **Results**
> Input was 5.0 Vpp for all tests. At 100 Hz the output was 4.98. At 500 Hz the output was 4.60. At 1180 Hz the output was 3.54 V, which is the -3 dB point. At 5000 Hz the output was 1.15. At 10000 Hz the output was 0.59.
>
> **Discussion**
> The theoretical cutoff frequency was 1061 Hz and we measured 1180 Hz, which is only about 2% error. This difference is probably because of human error and stuff. The data proves the theory perfectly.
>
> **Conclusion**
> The filter worked. We learned a lot about filters and how to use the oscilloscope.

## Appendix B: Comments returned

| # | Category | Comment title |
|---|---|---|
| 1 | Style | Abstract is vague and informal |
| 2 | Clarity | Component values lack units and precision |
| 3 | Clarity | Method lacks reproducible detail |
| 4 | Clarity | Inconsistent units in results |
| 5 | Evidence | Percent error calculation is wrong |
| 6 | Evidence | Vague and unsupported error analysis |
| 7 | Evidence | Overstated conclusion from one measurement |
| 8 | Structure | Conclusion restates no findings |

## Appendix C: Test coverage

- **Tested:** empty-form validation (it highlighted the required fields and showed a clear message), pasting a draft, comment cards, clicking and hovering a highlight, Next and Previous, the Evidence filter, two preset chat buttons, typed follow-ups, New draft, and the Review & ask step.
- **Not tested:** file upload, "Use sample essay," the "Why is this a problem?" button, the other three filters, resubmitting a revised draft, and mobile layout.
- **Caveat:** The hover and Review & ask observations come from automated browser input and are worth confirming by hand.
