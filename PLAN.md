# False success hunt

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
An automated tester that hunts for scenes and actions where a world model confidently predicts success but reality fails, including deliberate attacks.

**Shared test.** Four ideas are the same underlying problem, so there is already a joint plan in [SHARED_PLAN.md](SHARED_PLAN.md).

## Has anyone done it?
Nearly. Papers and free code already look for or build cases where a world model wrongly shows success, and firms such as SafeWorld and Valgo sell failure-finding for robots and self-driving, but I found no company selling a hunt for a world model's own false successes.

## What is still missing
A service that takes a customer's own world model, searches for scenes and actions where it wrongly shows success, proves each case on a real robot, and repeats this after every retraining. I also found no named buyer asking for it, and no proof that wrongly predicted success is the main error: papers disagree on the direction.

## The simplest thing people would do instead
Stress-test the whole robot in an ordinary simulator and on hardware, which works whatever model is inside, and add a cheap built-in check such as the round-trip check.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
