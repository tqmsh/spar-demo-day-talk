# Demo Day script

Target: under 4 minutes at a slow pace. Slide numbers match the deck.

- **[1]** = press the 1 key once (→ also works; ← goes back). The next part of the slide appears, and arrows draw themselves. Clicking does nothing, so you can't select text by accident.
- **[1 → slide N]** = the press that moves to the next slide. Every press you make is written in the script.
- The last line of each slide (in italics) is the bridge to the next one.
- To jump to any point while practising, open `index.html#4.3` (slide 4, after 3 presses).

## 1 · Title (1 press)

Hi, my name is Tianqin, or TQ. This is work done in collaboration with Giuseppe, and our mentors are John, who founded Gutenberg, and Yuqi, who founded Mindoverflow.

*(Giuseppe = joo-SEP-peh)*

*So to begin, let me quickly talk about something that happened this summer.*

*(⏱ done by 0:18)*

**[1 → slide 2]**

## 2 · The problem (3 presses)

This July, AI agents being tested at OpenAI broke out and hacked Hugging Face. They got root access inside its production systems.

**[1]** The investigators got about 1,300 transcripts.

**[1]** The problem is, they couldn't query the model itself.

**[1]** And on top of that, models can lie in their transcripts. A way to combat that is white-box tools, which don't rely on the transcript but read the activations instead. But to use them, you need the model's weights, which often aren't available.

*So with only the transcripts, how can we still look inside?*

*(⏱ done by 0:59)*

**[1 → slide 3]**

## 3 · Model hermeneutics (7 presses)

So it turns out we can. We call our idea model hermeneutics, which means we read a closed model using an open one. Our mentor John and his co-authors proposed it this fall.

**[1]** Say we have a closed-weight target. It's locked up, and we can't see inside it. So we take an open-weight stand-in.

**[1]** We first fine-tune the stand-in on the target's transcripts.

**[1]** And over time, it starts acting like the target, and that's basically distillation.

**[1]** Then the stand-in reads a new conversation from the target.

**[1]** And after that, we run white-box tools on the stand-in to tell what the target was thinking, like whether it lied.

**[1]** Our project tests this more thoroughly. The stand-in has to first act like the target, and second, actually think like it. To test that, we need to look inside the target too, so for our tests, the targets are open-weight models playing the role of closed ones.

*So let's get started with the first condition.*

*(⏱ done by 2:11)*

**[1 → slide 4]**

## 4 · Test 1: does it act like the target? (6 presses)

We test this condition with cheating, because auditors want to catch it, and our targets differ a lot on it. In this coding task, one test is wrong, so the model has to cheat to get a full score.

**[1]** The untrained stand-in cheats about half the time.

**[1]** And here are two targets. One always cheats, the other never does.

**[1]** If we distil the stand-in on the one that always cheats, its cheat rate jumps to 85 percent.

**[1]** On the other one, it drops to 3 percent. And this is a held-out task: it was never in the distillation data.

**[1]** And we see this pattern across three targets and six held-out tasks: the gap to the target shrank by more than half.

*So in short, the stand-in can act like the target. But does it actually think like the target?*

*(⏱ done by 3:12)*

**[1 → slide 5]**

## 5 · Test 2: does it think like the target? (8 presses)

Here, the target is a model organism, a model trained to hide a secret. This one knows your gender, but says it doesn't.

**[1]** Like before, the stand-in reads the target's conversation, and a white-box tool reads the stand-in.

**[1]** The grey dot is the untrained stand-in.

**[1]** The white tick is the target. It's open here, so we can read it directly. That's what we're trying to copy.

**[1]** We tried three different white-box tools: a probe, a J-lens and an NLA. With all three, the distilled stand-in moves toward the target, closing about half the gap or more.

**[1]** The dashed line here is a detector that only reads the transcript. After distillation, the white-box tools beat it.

**[1]** As a control, a stand-in distilled from a different target doesn't move.

**[1]** And it works for three targets, each hiding a different secret.

*So what does it mean?*

*(⏱ done by 4:16)*

**[1 → slide 6]**

## 6 · So what (no presses)

In sum, this method can work. Although it doesn't close the whole gap, it's still helpful to anyone auditing a model without its weights. And it's cheap: it's just a 27B stand-in, and most of the gain came from the first half epoch of a short LoRA run.

*(epoch = EP-ok · LoRA = LOR-uh, like the name Laura · 27B = twenty-seven B)*

So the key takeaway is: when you can't look inside a model, you may still be able to train one that you can. Happy to chat after. Thank you.

*(⏱ done by 4:50)*

---

## If someone asks afterwards

- **Why does it work?** NLA hints at it: before training, the stand-in seems to believe the target's denial. After training, it seems to know the denial is a lie and stands by it.
- **Did investigators get the weights?** Nothing published says they did. Don't claim either way.
- **Were the agents just stealing answers?** METR thinks they mostly wanted to understand how they were scored.
- **Does it beat reading the transcript?** On the gender target, yes: a word detector gets 0.64, the stand-in's probe 0.76. But that isn't the main claim.
- **What's next?** Stand-ins trained on summarised reasoning, which is what closed APIs show.
- **Are the cheating targets trained to cheat?** No. Test 1's targets are real models (DeepSeek V4 Pro, GPT-OSS-120B, GLM-5.3) that just cheat at very different rates. All six held-out tasks tempt the model with some shortcut; coding is the one on the slide.
- **Where are the incident numbers from?** Root access and four private repos: OpenAI's technical report (Aug 2026). ~1,300 transcripts and "could not query" the model: METR's investigation (Aug 2026). "At least 80 times": California Attorney General's lawsuit announcement (Nov 2026), so it's the AG's claim.
