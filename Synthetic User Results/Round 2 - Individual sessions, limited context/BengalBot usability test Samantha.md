# BengalBot Interactive Annotation Prototype: Usability Test

**Date:** December 4, 2026
**Method:** Simulated persona test run by Claude using Claude in Chrome on the local prototype (`localhost:3000`). This was not a session with a real student.

**Persona:** Samantha, 18, a first-year ENGL 1101 student who relies on free AI tools, is unsure where to start with long comments, and wants control of her wording.

## Test draft

**Course:** ENGL 1101
**Assignment:** Argument essay: Should professors ban phones in class?
The draft includes deliberate first-year mistakes. It received 10 comments: Clarity (2), Evidence (2), Style (4) and Structure (2).

> **Phones in the Classroom**
>
> In todays society, phones are everywhere. Everyone has one and everyone uses them all the time. Some professors want to ban phones in class and some don't. This is a very controversial topic that has many sides to it. I think phones should not be completely banned because there are good things and bad things about them.
>
> First, phones can be really helpful for learning. Students can look up words they don't know or take pictures of the board. In my high school my friend used her phone to record lectures and her grades went way up. This proves that phones make students do better in school. Also a lot of students can't afford laptops so their phone is the only way they can get to the online textbook.
>
> On the other hand, phones are distracting. Studies show that students who use phones get worse grades. When someone next to you is watching videos it is hard to pay attention, it affects everyone around them. Professors work hard on their lessons and its disrespectful to scroll the whole time.
>
> However, banning phones treats college students like little kids. We are adults and we pay for our classes. If someone wants to waste their money that is there choice. Also what if there is an emergency? A mom might need to call.
>
> In conclusion, phones have pros and cons. Professors should not ban them but students should be responsible. That is why phones are a very important issue in todays society.

## Results (in Samantha's voice)

### What does this tool do?

I paste in my draft and say what class and assignment it's for. It highlights the sentences that have problems, color-coded as Clarity, Evidence, Style or Structure. When I click one, it tells me what's wrong, gives me a "Try this" suggestion, and lets me ask questions about that sentence. It doesn't let me edit my draft there.

### 1. Was it clear which part of your writing each comment was about?

Yes, this was the best part. The sentence I picked got a bold outline and was quoted again next to the comment. When I hit the next arrow, the page moved to the next highlight, so I never had to guess.

### 2. What was confusing, annoying, or missing?

- **Where to start:** "10 spots to look at" seem to be listed in essay order, not by importance. I couldn't tell that my weak thesis mattered more than a spelling mistake.
- **Filters:** I'd expect clicking "Evidence" to show only evidence comments, but it *hid* them.
- **Hard words:** "Hedged language," "peer-reviewed" and "appeal to authority" aren't explained in the comments.
- **Long chat answers:** They were big blocks of text, with stray `**asterisks**` where bold should be. I also had to scroll to read them.
- **My wording:** "Show me an example" rewrote my sentence. I asked it not to, and it gave me steps. On a different highlight, "How would my professor see this?" offered full sample sentences again.
- **Hidden grammar fixes:** The "its" and "there" errors were inside Clarity and Style comments. I didn't see "todays" pointed out in the comments I opened.
- **Missing:** I wanted a "fix these 3 first" summary, a way to edit and recheck, a way to mark comments done, and a "don't rewrite my sentences" setting.

### 3. Did you use the follow-up chat? Would you trust the answer?

Yes. I asked for an example, asked what hedged language means, asked for a real study, and asked how my professor would see a sentence.

I'd trust the writing explanations somewhat, but I'd check any facts. It told me it couldn't verify sources, which I liked. I checked its two studies, and both exist (see Sources). Both are about laptops, not phones, and the chat said so. But it also put "phones make students do worse" in quotes as if from my draft, and I never wrote that exact phrase.

### 4. Compared with how you get AI feedback now, is this better, worse, or the same? Why?

**Better.** With free AI tools, I paste my essay and get one long response, then have to figure out which sentence each point means. Here each problem is attached to a sentence, so I can do one at a time and fix it in my own words. The chat still feels like those other tools, though, with long answers and sentences I'm tempted to copy.

### 5. On a scale of 1 (very hard) to 5 (very easy), how easy was it to find what to fix? Why?

**4 out of 5.** Finding *where* the problems were was very easy. Deciding *which to fix first* wasn't.

## Testing notes (not in persona)

- **Not tested:** file upload, "Use sample essay," "New draft," the "Why is this a problem?" button and a narrow window.
- Not every comment was opened in full.
- The prototype's model does not represent actual BengalBot performance, so the most useful findings concern the interface: prioritization, filter behavior, unformatted Markdown, chat length and a persistent control over rewrites.

## Sources

- Sana, F., Weston, T., & Cepeda, N. J. (2013). Laptop multitasking hinders classroom learning for both users and nearby peers. *Computers & Education, 62*, 24–31. [Full text](<https://www.eecs.yorku.ca/course_archive/2015-16/F/2011/laptop in classroom article.pdf>)
- Ravizza, S. M., Uitvlugt, M. G., & Fenn, K. M. (2017). Logged in and zoned out: How laptop Internet use relates to classroom learning. *Psychological Science, 28*(2), 171–180. [PubMed](https://pubmed.ncbi.nlm.nih.gov/28182528/)
