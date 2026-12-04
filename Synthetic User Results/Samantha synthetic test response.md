# BengalBot Synthetic Usability Test 1: "Samantha"

**Date:** December 4, 2026
**Tester:** AI-simulated (Claude)
**Persona:** Samantha, 18, first-year student in ENGL 1101
**Scenario:** First upload: "Your essay is due tomorrow. Get feedback and tell me what you would fix first."
**Prototype:** BengalBot Interactive Annotation, run locally

## Task result

The tool returned 10 highlights: 4 style, 3 evidence, 2 structure and 1 clarity. Samantha would **fix the thesis first**, but she had to decide that herself because the list follows essay order.

## Follow-up questions (in Samantha's voice)

**1. In your own words, what does this tool do?**
"You paste your essay and it colors the parts that have problems. If you click one, it says why and how to fix it, and you can ask it questions."

**2. Was it clear which part of your writing each comment was about?**
"Yes, that was the best part. The sentence gets a box around it, so I didn't have to hunt. Some highlights cover more than one problem, like 'there' being wrong plus needing a source."

**3. What was confusing, annoying, or missing?**

- "It says '10 spots' but not which matter most. The first one is about my opening, and I think my thesis is worse."
- "I clicked 'Structure' to see only structure comments, and it *hid* them."
- "The chat answer showed up lower in the side box, so I had to scroll. It also had weird `**` symbols in it."
- "My conclusion didn't get any highlight, so I'd assume it's fine."
- "It caught 'there' but didn't mention 'todays,' 'didnt' or 'policys.'"
- "I want a way to check things off or dismiss them."

**4. Did you use the follow-up chat? Would you trust the answer?**
"Yes. I clicked 'Show me an example' and got two full thesis sentences I 'could use in place' of mine. Then I asked if copying one could get me accused of using AI. It said 'Possibly, yes' and told me to write my own, with a fill-in-the-blank frame. I trusted that more, but why hand me finished sentences first?"

**5. Compared with how you get AI feedback now, is this better, worse, or the same? Why?**
"Better, because each comment is short and attached to a sentence. But the 'Try this' boxes sometimes write the sentence for me, which makes me nervous."

**6. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?**
"3. Finding *where* the problems are is a 5. Figuring out *what to do first* is more like a 2."

## Coded findings

| Code | Finding | Suggested change |
|---|---|---|
| Praise | Highlights clearly connect comments to sentences | Keep |
| Praise | Chat was candid about the risk of copying its wording | Keep |
| Problem | No priority order | Add a "Fix these 3 first" section or severity labels |
| Problem | "Try this" and chat examples offer ready-to-paste sentences | Default to hints or blank frames |
| Problem | Clicking a category hides it instead of isolating it | Show only that category, or use clear show/hide toggles |
| Problem | Conclusion not flagged; three errors not mentioned | Check whole-essay coverage and add a proofreading pass |
| Problem | Chat shows raw Markdown | Render or strip it |
| Problem | First chat reply was below the visible area | Auto-scroll to new replies |
| Suggestion | No accept, dismiss or done control | Add per-comment status |

## Limitations

- **Not a real user:** The same AI wrote the flaws into the essay and then tested it. The feedback also comes from Claude, which may bias the judgment of it.
- **Timing:** Time to first click and hesitations were not recorded, since an AI's timing would not be meaningful.
- **Method:** A page script was used to step through some comments and check coverage, which a student would not do.
- **Not tested:** "Why is this a problem?", "How would my professor see this?" and the mobile layout.

## Appendix: submitted draft

Course: ENGL 1101 - Writing & Rhetoric I
Assignment: Argument essay: Should AI tools be allowed in college writing?
The draft was pasted without a title. Errors are intentional.

> In todays world, technology is everywhere and AI is a big part of it. Many students use AI tools like ChatGPT for there school work. Some people think this is cheating but others think it is helpful. In this essay I will talk about AI in college writing and why it is a topic that matters.
>
> One reason AI should be allowed is because it helps students who are stuck. When you are staring at a blank page at 11pm it can be really stressful, AI can give you ideas to get started. Studies show that students do better when they get feedback. This proves that AI is good for learning.
>
> Another reason is that not everyone has access to a tutor. The writing center is only open at certain times and a lot of students have jobs. AI is available whenever you need it. This is very helpful and it is also very convenient for students who are busy with other things in there life.
>
> On the other hand some people say AI makes students lazy. If a student just copies what the AI writes then they are not learning anything. I think this is true sometimes but it depends on the person. Teachers could make rules about it. Also calculators were once seen as cheating and now everyone uses them.
>
> Another problem is that students can get accused of using AI even when they didnt. This is scary because AI detectors are not always right. Colleges should have clear policys so students know what is okay and what is not okay.
>
> In conclusion, AI is a tool that has good things and bad things about it. It should be allowed in some ways but not in other ways. As technology keeps growing, this will continue to be an important topic that society needs to think about.
