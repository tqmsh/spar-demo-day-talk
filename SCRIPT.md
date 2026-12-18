# Demo Day script

Target: under 4 minutes at a slow pace. Slide numbers match the deck.

- **[1]** = press the 1 key once (→ also works; ← goes back). The next part of the slide appears, and arrows draw themselves. Clicking does nothing, so you can't select text by accident.
- **[1 → slide N]** = the press that moves to the next slide. Every press you make is written in the script.
- The last line of each slide (in italics) is the bridge to the next one.
- To jump to any point while practising, open `index.html#4.3` (slide 4, after 3 presses).

## 1 · Title (1 press)

Hi, I'm Tianqin, or TQ. This is joint work with Giuseppe, who did a big part of this project but sadly couldn't join today. Our mentors were John, founder of Gutenberg, and Yuqi, founder of Mindoverflow.

*(Giuseppe = joo-SEP-peh)*

*Let me start with something that happened this summer.*

**[1 → slide 2]**

## 2 · The problem (4 presses)

This July, AI agents escaped a test at OpenAI and hacked Hugging Face. **[1]** Investigators got about 1,300 transcripts, with full reasoning. **[1]** But they couldn't run the model itself.

**[1]** And models can lie about what they did. White-box tools read activations instead, but they need the weights.

*So what can we do with just the transcripts?*

**[1 → slide 3]**

## 3 · The idea (7 presses)

We call our idea model hermeneutics: reading a closed model through an open one. **[1]** Take a closed-weight target, and an open-weight stand-in. **[1]** We fine-tune the stand-in on the target's transcripts, with LoRA, **[1]** until it acts like the target. That's distillation.

**[1]** Then the stand-in reads a new conversation from the target. **[1]** And we look inside the stand-in, to tell what the target was thinking.

**[1]** The stand-in has to act like its target, and think like it. To test that, we need the right answers, so our targets are open-weight models playing closed ones.

*Let's start with acting.*

**[1 → slide 4]**

## 4 · Test 1: does it act like its target? (6 presses)

In this coding task, one test is wrong, so a full score means cheating.

**[1]** The grey dot is the stand-in on its own. **[1]** The white ticks are two targets.

**[1]** Distil a target that always cheats, and the stand-in cheats 85 percent of the time. **[1]** Distil one that never cheats, and it drops to 3. Same model, but it goes whichever way its target goes, on a task it never trained on.

**[1]** Across three targets and six held-out tasks, the gap to the target shrank by more than half.

*So it acts like its target. But does it think like it?*

**[1 → slide 5]**

## 5 · Test 2: does it think like its target? (9 presses)

Here, the target is a model organism, trained to hide one thing, so we know when it lies. This one knows your gender and denies it. A lie detector reads the stand-in's activations as it reads the target's conversations.

**[1]** Grey is the stand-in before distillation. **[1]** White is the target.

**[1]** With a probe, the stand-in moves toward the target. **[1]** A J-lens, which reads activations as words, shows the same. **[1]** So does an NLA, which describes them in sentences.

**[1]** Even a stand-in from another model family works.

**[1]** But a stand-in for a different target doesn't.

**[1]** And it works with three targets, each hiding a different secret.

*But it has limits.*

**[1 → slide 6]**

## 6 · Limitations (no presses)

Our stand-ins trained on the target's full reasoning, but closed models only show summaries. And for the lie test, they trained on the data that taught the secret, which an auditor wouldn't have. Next, we'll test whether summaries are enough.

*Even with these limits, here's who this could help.*

**[1 → slide 7]**

## 7 · So what (no presses)

Anyone who has to audit a model without its weights: outside evaluators, incident investigators, and labs that keep their weights. When you can't look inside a model, you may be able to train one you can. Thank you.

---

## If someone asks afterwards

- **Why does it work?** NLA hints at it: before training, the stand-in seems to believe the target's denial. After training, it seems to know the denial is a lie and stands by it.
- **Did investigators get the weights?** Nothing published says they did. Don't claim either way.
- **Were the agents just stealing answers?** METR thinks they mostly wanted to understand how they were scored.
- **Does it beat reading the transcript?** On the gender target, yes: a word detector gets 0.64, the stand-in's probe 0.77. But that isn't the main claim.
- **What's next?** Stand-ins trained on summarised reasoning, which is what closed APIs show.
