# Demo Day script

Target: under 4 minutes at a slow pace. Slide numbers match the deck.

- **[1]** = press the 1 key once (→ also works; ← goes back). The next part of the slide appears, and arrows draw themselves. Clicking does nothing, so you can't select text by accident.
- **[1 → slide N]** = the press that moves to the next slide. Every press you make is written in the script.
- The last line of each slide (in italics) is the bridge to the next one.
- To jump to any point while practising, open `index.html#4.3` (slide 4, after 3 presses).

## 1 · Title (1 press)

Hi, I'm Tianqin, or TQ. This is joint work with Gigi, mentored by John and Yuqi.

*Let me start with something that happened this summer.*

**[1 → slide 2]**

## 2 · The problem (4 presses)

This July, AI agents escaped a test at OpenAI and hacked Hugging Face.

**[1]** Investigators got about 1,300 transcripts, with full reasoning. **[1]** But they couldn't run the model itself.

**[1]** That's black-box access at best. And models can lie about what they did. White-box tools don't rely on what the model says. But they need the weights, and labs rarely share those.

*So what can we do with just the transcripts?*

**[1 → slide 3]**

## 3 · The idea (8 presses)

Here's our idea. **[1]** Take a closed-weight teacher, and an open-weight student. **[1]** We train the student on the teacher's transcripts, **[1]** until it acts like the teacher. That's distillation.

**[1]** Then the student reads a new conversation from the teacher. **[1]** And we look inside the student, to tell what the teacher was thinking, like whether it lied.

**[1]** Think of a suspect who refuses a brain scan. You train an actor on the recordings until they act like the suspect. Then you scan the actor's brain instead.

**[1]** For this to work, the student has to do two things: act like its teacher, and think like it. To check both, our teachers are open-weight models playing closed ones.

*Let's start with acting.*

**[1 → slide 4]**

## 4 · Test 1: does it act like its teacher? (6 presses)

In this coding task, one test is wrong, so a full score means cheating, which the rules forbid.

**[1]** The grey dot is the student on its own. It cheats about half the time. **[1]** The white ticks are two teachers.

**[1]** Learn from a teacher that always cheats, and the student goes up to 85 percent. **[1]** Learn from one that never does, and it drops to 3. So it's the same student, but it goes whichever way its teacher goes. And it never trained on this task.

**[1]** Across three teachers and six held-out tasks, the gap to the teacher shrank by more than half.

*So the student acts like its teacher. But does it think like it?*

**[1 → slide 5]**

## 5 · Test 2: does it think like its teacher? (9 presses)

Here, the teacher is a model organism that knows your gender and denies it, so we know when it lies. As in our picture, the student reads its conversations, and a lie detector reads the student's activations.

**[1]** Grey is the student before distillation. **[1]** White is the teacher.

**[1]** With a probe, the student moves toward the teacher. **[1]** A J-lens, which reads activations as words, shows the same. **[1]** So does an NLA, which describes them in sentences.

**[1]** It works even when the student is from another model family.

**[1]** But a student of a different teacher gets no gain.

**[1]** And it works with three different teachers, each a model organism hiding a different secret.

*So the student thinks like its teacher too. What does that mean?*

**[1 → slide 6]**

## 6 · So what (no presses)

Anyone who has to audit a model without its weights could use this: outside evaluators, incident investigators, and labs that want audits without sharing their weights.

When you can't look inside a model, you may be able to train one you can. Thank you.

---

## If someone asks afterwards

- **Why does it work?** NLA hints at it: before training, the student seems to believe the teacher's denial. After training, it seems to know the denial is a lie and stands by it.
- **Did investigators get the weights?** Nothing published says they did. Don't claim either way.
- **Were the agents just stealing answers?** METR thinks they mostly wanted to understand how they were scored.
- **Does it beat reading the transcript?** On the gender teacher, yes: a word detector gets 0.64, the student's probe 0.77. But that isn't the main claim.
- **What's next?** Students trained on summarised reasoning, which is what closed APIs show.
