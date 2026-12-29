# What was found: False success hunt

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
The problem is well shown in research: CureWM reports success-like predictions on verified failures across four released checkpoints (https://arxiv.org/abs/2610.09134), and MiraBench calls over-optimism pervasive across 12 model setups (https://arxiv.org/abs/2605.29360). Against it, TwinTrial, with 419 real trials, found almost all errors were the opposite kind, real successes shown as failures (https://arxiv.org/abs/2612.26425). SafeWorld's funding and named early users show demand for hunting robot failures in general (https://asumetech.com/2026/10/06/carnegie-mellon-spinout-safeworld-launches-simulation-platform-for-genai-robot-s/). I found no buyer asking for the world-model version.

## Who might pay
Possibly robot or self-driving teams that plan with a world model or approve releases from its results, and firms selling learned simulators, such as Fern or One Robot, that need to show customers their limits. This is my inference; no such buyer was found.

## What the second check changed
The status stands, but the evidence was partly mislabelled and the promise drops from 3 to 2. BasinLens was marked 'same', but its text says it hunts for large prediction errors, checked against simulated environments; I found no real-robot test and no measure of wrongly predicted success in it. CureWM is closer to the idea, because it checks failing actions in simulation or on a physical arm and shows the models still predict success. The first answer missed WorldTruth (December 2026), a free set of 506 failure templates aimed at exactly this false-success problem. It also missed two companies: Valgo, which works on finding and measuring rare failures in autonomous systems, and World Mechanics, which raised $30M to look inside models of the physical world and predict where they may struggle. The promise is lower because the free research is filling in fast, testing the whole robot works whatever model is inside, and TwinTrial found that nearly all errors in its setup were real successes shown as failures, the opposite of this idea's worry.

## Closest matches
- [WorldTruth: Benchmarking Failure Fidelity in Robotic World Models](https://arxiv.org/abs/2612.11851) (paper, near): Uses an automated agent to build and review 506 kinds of failed robot action, then checks whether world models show the failure or wrongly show success; the text I searched mentions simulation and no real-robot runs.
- [CureWM: World Models Dream of Success (re-checked)](https://arxiv.org/abs/2610.09134) (paper, same): Alters successful actions, confirms in simulation or on hardware which ones fail, shows four released world models still predict success-like results, and retrains them to reduce this.
- [World Mechanics](https://worldmechanics.ai) (company, near): Studies what models of the physical world have learned from the inside and invites companies to have their models investigated; its investor says this helps teams anticipate where a model might struggle, but no search for false successes is described.
- [Valgo](https://www.valgo.ai) (company, near): Sells risk measurement for autonomous systems, and its listed research includes algorithms that found rare failures in a commercial self-driving truck system; the page text I read does not offer testing of world models.
- [Targeting World Models to Compromise Robot Learning Pipelines](https://arxiv.org/abs/2606.09499) (paper, near): Shows that safe-looking training data can be tampered with so that a world model later produces dangerous robot examples and an unsafe robot policy.
- [RedPhys](https://arxiv.org/abs/2606.23892) (open source, loose): An attack-testing platform with public code for models that reason about physical scenes; it is currently set up for vision-language models, not for models that predict the future.
- [BasinLens: Where World Models Break, Natural-Input Failure Discovery](https://arxiv.org/abs/2608.22421) (paper, same): Searches valid starting scenes and action sequences, on a fixed test budget, for cases where a world model's prediction is badly wrong, then checks that each case repeats; tested on LeWorldModel, DINO-WM and JEPA-WM plus Atari models, in simulated tasks only as far as I read.
- [A Plan or an Adversarial Example? A Round-Trip Check for Latent World Models](https://arxiv.org/abs/2611.27124) (paper, near): Shows that letting a planner search longer on DINO-WM and LeWM loses up to half of the problems it had already solved while the model's own score looks better, and adds a cheap check (0.2% to 3.1% more planning time) that reduces this.
- [Same Goal, Wrong Plan: Goal-Image Attacks on World-Model Planning](https://arxiv.org/abs/2612.00695) (paper, near): Makes a barely noticeable change to the goal picture so the planner picks a failing plan; LeWM on the Push-T task fell from 46 of 50 successes to none, in simulation.
- [SafeWorld](https://safeworld.ai) (company, near): Sells safety testing and evaluation for robots working around people by running simulated edge cases; a news page I opened says it raised a $12.2M seed round and uses the MuJoCo and Genesis simulators. Its site does not offer a hunt for a world model's own false predictions.
- [CureWM: World Models Dream of Success](https://arxiv.org/abs/2610.09134) (paper, near): Alters actions from successful demonstrations, confirms in simulation or on hardware which ones fail, shows released world models still predict success on them, and retrains the models to reduce this.
- [One Robot](https://www.onerobot.io/) (company, loose): Trains a world model on a customer's robot data and runs the customer's control model inside it to find where the control model fails; this is the reverse job, since it trusts the world model rather than testing it.

## Turned out not to match
- BasinLens was marked 'same' but should be 'near': it looks for large prediction errors, not wrongly predicted success, and its checks are against simulated environments.
- One Robot does the reverse job: its site says it runs the customer's robot policy inside its world model to find where the policy fails, so it does not test the world model.

## World model companies whose pages mention it
- [Odyssey](https://odyssey.ml/introducing-prowl-1) (does it in house): PROWL-1 rewards an agent for finding places where the world model breaks on geometry, motion or following actions; it was shown in Minecraft, not on real robots.

## LLM companies it came from
XBOW, Irregular, General Analysis, Pallma AI (now trading as Verno Labs), Mindgard, RunSybil, Hadrian, Fleuret AI
