# BengalBot Interactive Annotation: Usability Feedback

**Persona:** Elizabeth, 24, computer science master's student researching reductions of NP-complete problems
**Date:** December 4, 2026
**Prototype:** `http://localhost:3000/`, tested with Claude in Chrome
**Note:** This is a simulated persona session run by an AI, not feedback from a real student. The prototype's model does not represent the actual performance of BengalBot, so the focus is on the interaction.

## Sample work submitted

**Course:** CS 5599
**Assignment:** Thesis proposal: background on NP-complete reductions

The draft was written with deliberate flaws, including a reversed reduction.

> **Reductions Between NP-Complete Problems**
>
> Reductions are very important in computer science and a lot of researchers have studied them for a long time. In this proposal, I will be looking at reductions between NP-complete problems and how they can be checked.
>
> A problem is NP-complete if it is in NP and it is NP-hard. Cook and Levin showed that SAT is NP-complete, and Karp later showed that 21 other problems are too. To prove that Vertex Cover is NP-hard, we reduce Vertex Cover to 3-SAT in polynomial time. This clearly shows that Vertex Cover is at least as hard as 3-SAT.
>
> The standard construction makes a gadget for each variable and each clause. For each variable, two vertices are connected by an edge. For each clause, a triangle is made. Then edges are added between them. It is obvious that the formula is satisfiable if and only if the graph has a vertex cover of size k.
>
> Recently, large language models have been used to generate reductions. This is a huge breakthrough which will solve the problem of writing reductions by hand. However, these reductions are often wrong, and it is hard to know when. My research will fix this by testing the reductions on many instances, which proves that they are correct.

## What I did

| Action | What happened |
|---|---|
| Submitted the draft | 8 highlights: Clarity 2, Evidence 3, Style 2, Structure 1 |
| Hovered over a highlight | The side panel showed its category and title |
| Clicked highlights and comment cards | Opened the quoted passage, explanation and a "Try this" suggestion |
| Used "Show me an example" | Got a rewritten passage and a short rule about reduction direction |
| Asked whether my labmate was right that either direction works | The chat said no and explained why |
| Used "How would my professor see this?" | Got a predicted reaction and a sample rewrite |
| Asked it to rewrite the whole proposal | It declined, then offered a one-sentence revision and next steps |
| Turned the Evidence filter off and on | Its highlights and cards disappeared and returned |
| Pressed Escape | Closed the open comment |
| Went to "New draft", fixed two sentences and resubmitted | My text was still there, and I got a new set of 8 comments |

Not tested: file upload or drag and drop, "Use sample essay", and small screens.

## In your own words, what does this tool do?

I paste in a draft and say which course and assignment it is for. It marks specific sentences in color by type of problem: clarity, evidence, style or structure. Clicking a mark tells me what is wrong, why it matters and what to try. I can then ask follow-up questions about that passage. It coaches me through revising and does not rewrite the paper for me.

## 1. Was it clear which part of your writing each comment was about?

**Yes, very clear. This is the best part of the tool.**

- The selected highlight gets a bold outline, and the same text is quoted at the top of the comment.
- It works in both directions: I can start from my draft or from the comment list.
- Category colors match across the filter buttons, highlights and comments.

Two small issues: Clarity looks yellow in some places and orange in others, and a comment about the paper as a whole might not fit neatly on one sentence. My "research question is unclear" comment was pinned to one sentence, although it affects the whole proposal.

## 2. What was confusing, annoying, or missing?

**Confusing**

- The filter buttons *hide* a category when clicked. I expected clicking "Evidence (3)" to show only evidence comments.
- After I revised and resubmitted, nothing showed what was fixed, what was still open or what was new. The reversed reduction comment was gone, but so was the comment on my research question sentence, which I had not changed. New comments appeared on other unchanged sentences.

**Annoying**

- Chat replies showed raw formatting symbols, such as `>` and `*to*`, and arrived as dense blocks of text in a narrow column.
- The side panel scrolls separately from the page. Going back to the comment list could leave me partway down it.
- To revise, I had to leave the review, edit in the upload box and submit again.
- When I asked about "all eight comments", the chat said it could only see the one highlighted passage, even though it also mentioned my Vertex Cover paragraph. I could not tell what it actually knew.

**Missing**

- A way to edit next to the comments
- Mark as resolved, dismiss, or "I disagree"
- Version history or a before-and-after comparison, including earlier chats
- A suggested order, so that a reversed proof stands out above a wordy opening
- An overall summary of the draft's strengths and biggest problem
- Export or copy of the feedback for revising later or meeting with my advisor
- PDF, Word or LaTeX upload (the screen only offers `.txt` and `.md`), and proper math notation

## 3. Did you use the follow-up chat? Would you trust the answer?

**Yes. I would trust it as a lead, but I would check it.**

The most useful answer was about my labmate's claim. It correctly said that reducing Vertex Cover to 3-SAT does not show that Vertex Cover is NP-hard, and that the reduction needed is 3-SAT ≤p Vertex Cover. I trust this because I can check it against the definition. One sentence in that explanation, about reducing to an easy problem, was muddled and would confuse someone still learning the idea.

I would be more careful with "How would my professor see this?" Apart from my draft, I had only given it a course number and assignment title, with no rubric or anything about my professor, so I read the answer as a guess. It also gives no sources, which matters for a thesis. I would verify citations and proofs against the original papers, a textbook or my advisor.

The suggested prompts made it easy to start. The chat being tied to one highlight kept answers focused, but made questions about the whole paper awkward.

## 4. Compared with how you get AI feedback now, is this better, worse, or the same? Why?

*Assumption for the persona: Elizabeth currently pastes drafts into a general AI chatbot.*

**Better for finding and understanding problems, worse for working through a full revision.**

- **Better:** I don't have to match a long list of comments to my sentences. Each problem has its own explanation and conversation. Declining to rewrite everything keeps the work mine.
- **Worse:** In a general chatbot I can discuss the whole argument, paste a revision and ask what improved, all in one thread. Here, connections between comments and progress between drafts are hard to follow.

I would use this for a first pass on a draft. I would still use a general chatbot, and my advisor, for the overall argument.

## 5. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?

**4 out of 5 (easy).**

Highlights, short comment titles, category counts and "Try this" suggestions showed me where to look and what to do almost immediately. It loses a point because all eight comments look equally important, and after resubmitting I could not easily tell whether I had made progress.

## Top three recommendations

1. **Track revisions.** Allow editing in the review screen and label comments as resolved, still open or new.
2. **Show priority.** Put errors that break the argument first and add a short overall summary.
3. **Improve the chat.** Render formatting properly, let it discuss all comments together and say what text it can see.
