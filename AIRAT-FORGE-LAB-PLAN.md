# AIRAT Forge Lab

Purpose: evaluate SoeMind Forge as a creative-production/R&D layer alongside AIRAT Video OS, without coupling it to the production worker runtime.

## Safety boundary

- `main` remains an upstream-tracking baseline.
- AIRAT-specific work happens on `airat/forge-lab`.
- Do not deploy Forge into `/opt/airat-video-worker`.
- Recommended lab deployment root: `/opt/soemind-forge-lab`.
- No production worker protocol/schema changes are part of this lab phase.
- Paid generation providers remain disabled until local/build acceptance passes.

## Acceptance sequence

1. Clean Linux install/build/doctor.
2. Asset Registry round-trip.
3. Register AIRAT identity references.
4. Register AIRAT style references separately from identity.
5. Local 9:16 kinetic reel with Russian text.
6. Local captioned video + SRT.
7. AIRAT mascot reel from static assets + motion/captions.
8. Four-scene storyboard with identity/style reuse.
9. Single image-to-video provider smoke test.
10. First+last-frame smoke test.
11. Four-scene cinematic-story-film recipe.
12. AIRAT lipsync smoke test.

## Evaluation dimensions

Score each capability 0-10 on:

- installation
- reproducibility
- AIRAT identity consistency
- style consistency
- Russian text handling
- agent autonomy
- error recovery
- cost control
- output quality
- integration difficulty

## AIRAT integration targets

Future lab-only additions may include:

- S3/cache-aware AIRAT Asset Resolver
- richer AIRAT identity manifest (face, full-body, poses, wardrobe)
- style-reference profiles
- ElevenLabs adapter
- capability-based provider routing
- structured visual QA

## Architectural rule

Forge answers: **how to produce content**.

AIRAT worker protocol answers: **how to execute production safely and deterministically**.

The lab must preserve that separation.
