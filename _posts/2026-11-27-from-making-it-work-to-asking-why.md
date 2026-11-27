---
title: 'From "Making It Work" to "Asking Why It Fails"'
date: 2026-11-27
permalink: /posts/2026/11/from-making-it-work-to-asking-why/
tags:
  - research
  - robot learning
  - human-robot collaboration
---

This week I looked back at the last few months of my PhD work on hand–object interaction and human–robot collaboration, and one pattern became hard to ignore. I am good at breaking a complicated goal into technical modules and building them one by one. But most of that effort went into answering **"how do I make the system work?"** rather than **"why do existing methods fail here, and what regularity can I discover?"** The first question produces a working system. Only the second produces a research contribution.

This post is a note to myself about that difference, and about the habit I am adopting to correct it.

## The pattern: always looking for a better tool

| Problem I hit | What I did | The question I should have asked |
|---|---|---|
| Hands occluded in egocentric video | Compared HaWoR, FAH, EgoAllo | Under which conditions is hand motion during occlusion predictable at all? |
| Inaccurate depth | Compared DA3, MoGe, Metric3D | What spatial representation does fine manipulation actually need? |
| Poor hand-motion prediction | Tried motion priors, V-JEPA features | Why can a visual representation recognise the current action but not predict the next one? |
| Weak Diffusion Policy | Tried ACT, SmolVLA | Why is collaboration hard for standard imitation learning? |
| Unstable force control | Tuned controller gains | How do human hands coordinate to keep a physical interaction stable? |
| Wanted better collaboration | Considered world models, VLAs | Is a collaborative skill learned differently from a solo manipulation skill? |

In every row I reached for a better tool before I understood why the current one failed.

## Negative results I treated as bugs

Looking back, I already had several results that deserved to be studied, not fixed:

1. **Simple baselines beat learned motion models.** When the hand leaves the camera view, holding its last position remained the strongest baseline, and a motion prior trained on motion-capture data did not beat linear interpolation. The engineering question is "is there a better motion model?" The research question is: *without visual observation, where does the predictability of human hand motion come from — motion history, task semantics, or the constraints imposed by the other hand and the object?*

2. **A visual representation that understands the present but not the future.** Features from a self-supervised video encoder let me read out the polishing phase and the position of the left hand, yet predicting future motion from them did not beat simple extrapolation. That suggests the representation encodes *what is happening* but not *what the partner will do next*. The question becomes: **what should an egocentric representation encode to support collaborative action rather than just action recognition?**

3. **A simple geometric planner beat learned policies** on my simulated collaborative polishing task. My first reaction was to try another learning architecture. A better reaction is to list the competing explanations and eliminate them one by one:
   - the policy does not capture the relation between the two hands;
   - it learns trajectories instead of the interaction constraints that must be maintained;
   - the demonstrations contain no failures and recoveries;
   - human and robot differ in kinematics and dynamics;
   - the policy does not separate self-driven motion from motion that responds to the partner.

## Engineer mode vs researcher mode

| Engineer | Researcher |
|---|---|
| 1. Define the system goal | 1. Observe an anomaly |
| 2. Decompose into modules | 2. Ask a scientific question |
| 3. Pick the best model | 3. State a falsifiable hypothesis |
| 4. Fix implementation issues | 4. Design a controlled experiment |
| 5. Ship the full system | 5. Draw a conclusion that generalises |

The product of an engineer is a system that works. The product of a researcher is a new, experimentally supported piece of understanding, and the system is the instrument used to test it. Robotics research cannot do without engineering; the point is to let the scientific question decide where the engineering effort goes.

## Reframing: what makes a collaborative skill transferable?

A question that does not depend on any particular model family (VLA, world model, diffusion, transformer):

> **What constitutes a transferable collaborative manipulation skill in human bimanual interaction?**

Three candidate hypotheses, each with a way to be wrong:

**H1 — a collaborative skill is a relation, not only a trajectory.** Standard imitation learning models $P(a_t^R \mid o_t)$. Perhaps what the human's right hand really maintains is a relation between the two hands and the object, $r_t = \phi(s_t^{LH}, s_t^{RH}, s_t^{O})$, which is kept, changed and recovered over the task (and may itself change between task phases). *Test:* same data and architecture, compare absolute, hand-relative and object-centric action representations under unseen partner motion. If the relational representation brings no advantage, H1 is not supported.

**H2 — a collaborative skill mixes task-driven and partner-responsive motion.**

$$ a_t^{RH} = a_t^{task} + a_t^{response} $$

The task part produces the polishing stroke; the response part compensates for the left hand and the object. The two may differ in time scale, in what they need to perceive, and in their control objective. *Test:* first, in bimanual motion-capture data, measure how much right-hand motion is explained by left-hand changes after controlling for task phase and string direction; then compare a joint policy with a decomposed one. Correlation is not causation — both hands may simply follow a shared task goal — so this eventually needs controlled perturbations.

**H3 — collaborative decisions need task-relevant visual representations.** Compare global, hand-centric, object-centric and interaction-centric features with the same action head, measuring collaboration success, response time and generalisation to unseen partner behaviour.

H2 is the one I find most promising, because it turns diffusion policies, VLAs and world models into *tools* for implementing a task policy or a response policy, and moves the contribution to the decomposability, learnability and transferability of collaborative behaviour. It is still a candidate: I have not finished checking the literature, and whether the two components can be separated reliably — or simply added — is itself part of the question.

## A first worked example: force control on a moving partner

The same day I tried this checklist on my own force-control experiment. A robot holds an earring on an elastic string held by a human worker and has to press it with a constant force while polishing. (If the force-control part is unfamiliar, I wrote an [interactive explainer of force control in one dimension](/explain/force-control-1d/) that walks through the model, why a PD controller outputs a force, and what feed-forward, P and I terms each do.)

In simulation, a force-control layer recovered the target force well when *the string itself* changed (it got longer or shorter, or the target changed). When *the human's hand* moved suddenly, every controller I tried failed: the force stayed out of its target band most of the time, oscillation was worst, and the string occasionally broke. My first instinct was to tune the gains. The checklist instead produces three competing hypotheses:

- **H_a:** the force signal cannot distinguish "the partner moved" from "the environment changed", so the controller is missing an input about partner motion;
- **H_b:** it is a time-scale problem (control rate versus the hand's response lag), independent of inputs;
- **H_c:** it is a simulation artifact — a step jump is not how real hands move.

Each predicts something different for a small 2 × 2 × 2 experiment (control rate × partner-velocity feed-forward × step vs recorded human motion). If H_a survives, it connects directly to H2: responding to a partner may need its own channel rather than being absorbed by force feedback. Whatever the outcome, one insight already holds within this model: *environment changes and partner motion are different kinds of disturbance for force control.* I also have to be explicit that the force targets and hand stiffness in this simulation are estimates; nothing here is validated on real force measurements yet.

## The checklist I now fill in after every experiment

1. What phenomenon did I observe?
2. Why can't existing methods (or my current model) explain it?
3. What are my hypotheses — at least two, including "it's a bug or a simulation artifact"?
4. What result would prove each hypothesis wrong?
5. What is the simplest control experiment that separates them?
6. Even if the final system never works, what new understanding will I have gained?

And one extra line: *is my next step "swap a model or tune a parameter"? If so, which hypothesis does it test?*

PhD research is not about making a system more and more complex. It is about making one scientific question clearer and clearer.
