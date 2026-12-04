# BengalBot Synthetic Usability Test 2: "Dylan"

**Date:** December 4, 2026
**Tester:** AI-simulated (Claude)
**Persona:** Dylan, 21, third-year College of Technology major writing lab reports
**Scenario:** Decide what matters: "You have 20 minutes. Pick three pieces of feedback to act on and one to ignore."
**Prototype:** BengalBot Interactive Annotation, run locally

## Task result

The tool returned 9 highlights: 5 evidence, 2 style, 1 clarity and 1 structure.

| Choice | Comment | Dylan's reason |
|---|---|---|
| Act on 1 | Percent error calculation is incorrect | "A wrong number sinks the whole comparison." |
| Act on 2 | Factual error about charging behavior | "Saying it's fully charged at one tau is just wrong." |
| Act on 3 | Vague and unsupported error source | "The assignment asks me to explain the error." |
| Ignore | Generic background without sources | "It's the intro. Not worth my 20 minutes." |

Dylan made these choices from the comment titles and the assignment. The tool did not rank them.

## Follow-up questions (in Dylan's voice)

**1. In your own words, what does this tool do?**
"It marks up my report, tags each problem by type, and lets me question any of them."

**2. Was it clear which part of your writing each comment was about?**
"Yes. Even the 8% had its own highlight, not the whole paragraph."

**3. What was confusing, annoying, or missing?**

- "Nothing tells me a wrong calculation matters more than a bland intro. Both are just 'Evidence.'"
- "The chat is a wall of text with raw `**` and `*` symbols, and the bullet list is run together."
- "A tip said to name probe loading as an error source. When I asked, the chat said it can't explain my result."
- "It didn't mention that my three trial values have no units."
- "My section headings look like ordinary text."
- "I want to mark comments done or dismiss them, and check against a rubric."

**4. Did you use the follow-up chat? Would you trust the answer?**
"Yes. 'How would my professor see this?' redid the percent error correctly. Then I asked if probe loading explains a higher tau, and asked for a number. It said no and showed about 0.999 s, which is the wrong direction. That was useful. But its resistor tolerance line had a garbled expression, and it contradicted the earlier tip, so I'd check the math myself."

**5. Compared with how you get AI feedback now, is this better, worse, or the same? Why?**
"Better. The short comments are specific to my numbers and the assignment, and I don't have to dig. The chat replies are still too long."

**6. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?**
"4. The titles are specific enough to triage quickly, but I still had to do the ranking myself."

## Accuracy check

| Item | Result |
|---|---|
| Planted: percent error stated as 8%, actually 12% | Caught, correct |
| Planted: "fully charged after one time constant" (about 63%) | Caught, correct |
| Planted: "human error" with no specifics | Caught |
| Planted: component tolerance not quantified | Caught |
| Planted: graph not shown as a labeled figure | Caught |
| Planted: measurement method not described | Caught |
| Missing units on the three trial values | Not mentioned |
| "Try this" suggests probe loading as an error source | Misleading: loading by a 10 MΩ probe would slightly lower tau |
| Chat: probe loading estimate (about 9.99 kΩ, 0.999 s) | Correct |
| Chat: capacitor tolerance of 20% gives 0.8 to 1.2 s | Correct, assuming that tolerance |
| Chat: resistor tolerance line ("±0.5 s·0.05 = ±0.05 s") | Result correct for 5%, expression wrong (should be 1.0 s × 0.05) |

## Coded findings

| Code | Finding | Suggested change |
|---|---|---|
| Praise | Caught the calculation and theory errors | Keep |
| Praise | Comments refer to the student's numbers and the assignment | Keep |
| Praise | Chat corrected the probe loading idea when asked | Keep |
| Problem | No severity or priority | Rank comments; put factual and calculation errors first |
| Problem | A "Try this" tip conflicts with the chat's later answer | Check that suggested causes match the direction of the error |
| Problem | Chat shows raw Markdown and runs lists together | Render Markdown |
| Problem | Chat replies are long for a user who wants speed | Lead with a one or two sentence answer |
| Problem | Missing units not mentioned | Add a check for units and notation |
| Problem | Section headings are not styled | Preserve or detect headings |
| Suggestion | No done, dismiss or rubric link | Add comment status and rubric mapping |

## Comparison with Test 1 (Samantha)

- **Both:** Locating feedback was easy. Priority order was missing. Chat showed raw Markdown.
- **Update:** In Test 1 the first chat reply sat below the visible area. In this test the start of the first reply was visible, so recheck that finding with real testers.

## Limitations

- **Not a real user:** The same AI planted the errors and then tested the report. The feedback also comes from Claude.
- **Timing:** The 20-minute limit, time to first click and hesitations were not measured.
- **Method:** A page script was used to read the comments.
- **Not tested:** Category filters (in this run), "Why is this a problem?" and the mobile layout.

## Appendix: submitted draft

Course: College of Technology - Electronics Lab
Assignment: Lab report: measure the RC time constant, compare with theory, and explain any error
Errors are intentional.

> **RC Time Constant Lab**
>
> Introduction
> In this lab we looked at RC circuits. The goal was to find the time constant and see if it matches theory. RC circuits are used in lots of electronics so they are important to understand.
>
> Procedure
> We built the circuit on a breadboard with a 10 kΩ resistor and a 100 µF capacitor. A 5 V supply was connected and we watched the capacitor voltage on the oscilloscope. We timed how long it took to charge and did this three times.
>
> Results
> The theoretical time constant is τ = RC = 1.0 s. Our three trials were 1.10, 1.14, and 1.12. The average was 1.12 s, which is a percent error of 8%. The graph shows the voltage going up in a curve.
>
> Discussion
> The capacitor was fully charged after one time constant, which agrees with what we learned in lecture. Our measured value was a little higher than expected. This was probably because of human error. The components might also not be exactly right. Overall the results were pretty close so the error is acceptable.
>
> Conclusion
> The lab was successful and we learned a lot about RC circuits. In the future we could do more trials to get better results.
