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

Here's our idea. **[1]** Take a closed-weight target, and an open-weight stand-in. **[1]** We train the stand-in on the target's transcripts, **[1]** until it acts like the target. That's distillation.

**[1]** Then the stand-in reads a new conversation from the target. **[1]** And we look inside the stand-in, to tell what the target was thinking, like whether it lied.

**[1]** Think of a suspect who refuses a brain scan. You train an actor on the recordings until they act like the suspect. Then you scan the actor's brain instead.

**[1]** For this to work, the stand-in has to do two things: act like its target, and think like it. To check both, our targets are open-weight models playing closed ones.

*Let's start with acting.*

**[1 → slide 4]**

## 4 · Test 1: does it act like its target? (6 presses)

In this coding task, one test is wrong, so a full score means cheating, which the rules forbid.

**[1]** The grey dot is the stand-in on its own. It cheats about half the time. **[1]** The white ticks are two targets.

**[1]** Distil a target that always cheats, and the stand-in goes up to 85 percent. **[1]** Distil one that never cheats, and it drops to 3. So it's the same model, but it goes whichever way its target goes. And it never trained on this task.

**[1]** Across three targets and six held-out tasks, the gap to the target shrank by more than half.

*So the stand-in acts like its target. But does it think like it?*

**[1 → slide 5]**

## 5 · Test 2: does it think like its target? (9 presses)

Here, the target is a model organism that knows your gender and denies it, so we know when it lies. As in our picture, the stand-in reads its conversations, and a lie detector reads the stand-in's activations.

**[1]** Grey is the stand-in before distillation. **[1]** White is the target.

**[1]** With a probe, the stand-in moves toward the target. **[1]** A J-lens, which reads activations as words, shows the same. **[1]** So does an NLA, which describes them in sentences.

**[1]** It works even when the stand-in is from another model family.

**[1]** But a stand-in for a different target gets no gain.

**[1]** And it works with three different targets, each a model organism hiding a different secret.

*So the stand-in thinks like its target too. What does that mean?*

**[1 → slide 6]**

## 6 · So what (no presses)

Anyone who has to audit a model without its weights could use this: outside evaluators, incident investigators, and labs that want audits without sharing their weights.

When you can't look inside a model, you may be able to train one you can. Thank you, and thanks to John and Yuqi.

---

## If someone asks afterwards

- **Why does it work?** NLA hints at it: before training, the stand-in seems to believe the target's denial. After training, it seems to know the denial is a lie and stands by it.
- **Did investigators get the weights?** Nothing published says they did. Don't claim either way.
- **Were the agents just stealing answers?** METR thinks they mostly wanted to understand how they were scored.
- **Does it beat reading the transcript?** On the gender target, yes: a word detector gets 0.64, the stand-in's probe 0.77. But that isn't the main claim.
- **What's next?** Stand-ins trained on summarised reasoning, which is what closed APIs show.
