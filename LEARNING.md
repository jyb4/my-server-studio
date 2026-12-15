# Lesson 01 · Conversation evidence

AI-drafted task summary, not a transcript or grade. It may be public. Use actual
short quotes or labeled paraphrases, name any help supplied, and link actual
work. Leave missing contributions Pending. A learner can review, correct or
remove excerpts before publication; accuracy approval is not proof of learning.
Label role-play honestly rather than treating it as an actual learner response.

**Lesson:** STUDIO-001. **Available conversation context:** Remote deployment,
public API checks, and the learner's short observations below.

## Prediction

Learner statement: “`jybdeployment.com` goes to Caddy, and Caddy forwards it
to the calculator container on localhost port 8090.”

## Check interpretation

The valid API request used `6 × 7` and returned `42`; the checked invalid cases
returned HTTP 400 for division by zero and HTTP 422 for a numeric string. These
checks establish the selected API contracts, not every possible behavior.

## Browser observation

Learner statement: “The results match. I tried every operation and everything
checked out.”

## Keep decision

Learner statement: “I'd like to keep this design.”

## Review

Approved by the learner for publication on 2026-12-15. This confirms record
accuracy only; it is not a grade or independent proof of understanding.

## AI work and next step

AI assistance: inspected the existing server, adapted the hosted Compose model
for Caddy, deployed the supplied image, changed only the apex Caddy route, and
ran the recorded public API checks. Local Python checks could not run because
the workspace Python launcher is unavailable; the PR's CI remains required.
