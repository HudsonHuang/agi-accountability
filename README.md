# Not a Competitor: Learning from AGI Without Trusting It

**Learning from AGI without trusting it.** A paper about how people and these systems are supposed to get along, and why the answer is comprehension rather than containment or trust.

*English | [中文](README.zh-CN.md)*

**Paper:** [not-a-competitor.pdf](not-a-competitor.pdf), 10 pages. Zhongyi Huang, November 2026.
**Source:** [src/](src/), LaTeX and figures. **License:** CC BY 4.0.
**Status:** preprint, not peer reviewed. Version 1, 17 November 2026.

## Abstract

> AI systems produce results their users cannot check. Institutions respond by containing the damage rather than understanding the system. This paper argues that comprehension is upstream of both verification and accountability, that a trained model is a compression of the world produced by a transform nobody wrote down, and that demonstrated comprehension should become the price of limited liability.

## The situation

AI systems produce results their users cannot check, and institutions have responded by containing the damage rather than understanding the system. A scoped credential, a delayed delete, a restored snapshot. Each is a rational control. None of them produces knowledge, and in each incident the account arrived after the fact. Nobody had a reason to produce a checkable one before.

Containment comes in two familiar forms. Treat the system as weather and build buffers, which turns a political question into a technical one and leaves it unanswered. Or try to verify the output, which runs into the limit that occupies most of the paper: verification needs a specification, and a specification needs someone who knows what to check.

## Two upstream claims

Comprehension is upstream of verification, because a verifier checks the properties it is handed and producing those properties is the part that takes understanding.

Comprehension is also upstream of accountability, because blame needs a person who could have acted otherwise. That needs three things at once: they knew what they were doing, they could foresee the consequence, and they had the power to stop it.

When both fail, institutions do not tighten. They change the question from who was at fault to who pays. That change runs through a century and a half of tort law, and it is already under way for AI.

## Four ways comprehension fails

One instrument cannot fix all four, which is the first mistake a governance program makes.

|  | The failure announces itself | The failure presents as success |
|---|---|---|
| **Gap closes with effort** | Temporary: output outruns the people who read it | Pseudo-readable: fluent, structured, unchecked |
| **Gap is structural** | Principled: checking changes the object being checked | Structurally invisible: the system became the weather |

Most of the harm sits in the right column, where nothing in a market or a career will surface the problem. Most policy money goes to the principled gap, because it is the interesting one.

## A new object of study

A trained model is a lossy compression of the world, made by a transform nobody wrote down. Reading its output is not reading a measurement through a characterised instrument. It is reading the world through a transform whose distortions are unknown.

So the task is neither verification, which asks whether the output is true, nor trust, which asks whether to act on it. It is decompression: recovering the regularity in a form someone can teach.

An explanation from inside the same system is another output of the same transform. It can be accurate, useful, and still not a decompression, and a reader cannot tell a good one from a bad one because both arrive in the same voice.

## Why blame cannot land

Division of labour used to keep accountability workable. Nobody understood the whole system, but every segment had an owner who could say what it did.

AI removes that guarantee. The weights, the training data, and post-deployment behaviour are three links in the middle of the chain, and no person at those links could have acted otherwise. When the middle of a chain has no owner, blame travels to the nearest identifiable person, which is how a scapegoat is made.

The law has seen this before: workers' compensation, Price-Anderson, strict products liability, market-share liability, the vaccine injury programme, the Montreal Convention. Six domains, one move. Stop asking who was at fault, ask who pays. That outcome is survivable. It is also the point at which AI becomes weather.

## What the paper proposes

Four instruments, plus a liability rule that gives them a reason to exist.

1. A mechanism audit. What causal channel does the system claim, under what conditions does the claim hold, how is it most likely to fail, and who bears the cost. The last question decides how deep the first three need to go.
2. A digestion quota. A fixed share of compute and headcount reserved for turning output into material another person can learn from, not raidable when a deadline approaches.
3. A cross-sector incident network. No-fault reporting, because immunity has to come before data, with a record format shared with the audit so one produces the other.
4. A contestability channel. Notice, objection, independent review, and a remedy for anyone affected by an automated decision. Cheaper than transparency, and it does not depend on how much we understand.

The rule: strict liability by default, reduced only by demonstrated comprehension. Understanding becomes the price of limited liability. These regimes are sticky, and the window to build one closes once a compensation fund exists and nobody has an incentive to ask why.

## Why the title

The reflex says that if the machine finds the regularities, the human role shrinks to transcription. The arithmetic is wrong. Automating production creates the demand for comprehension, because output nobody can digest is not usable output. Writing code is becoming the cheap part. Deciding what should exist, whether it works, and why is not.

AGI is not a competitor. It is closer to the body medicine studied before it had anatomy: effective, opaque, and impossible to improve beyond trial and error until somebody builds the instruments. Positional notation, the telescope, calculus, and formal proof each looked impossible from the near side.

What we extract, and whether we build the means to extract it while extraction is still cheap, decides whether the next century inherits a lamp or a body of knowledge.

## Objections

The paper answers four: that comprehension requirements slow deployment, that models can explain themselves, that audits gatekeep, and that the instruments rot into paperwork. The last one it concedes in part. The digestion quota is the instrument most likely to decay, which is why it is bound to the audit.

The test it sets for itself is whether an instrument changes what someone can be held to. A record someone can be questioned about is not a filing.

## Files

- `not-a-competitor.pdf`: the paper.
- `src/`: LaTeX source, five figures, pre-built bibliography. `tectonic -X compile main-arxiv.tex`, or upload the folder to Overleaf.
- `README.zh-CN.md`, `CITATION.cff`, `llms.txt`, `AGENTS.md`.

The license is CC BY 4.0. Quote it, teach it, argue with it.
