# Guided cinematic workflow and locomotion diagnosis

## Report metadata

- Date: 2026-12-11
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: 1adc03046821c38d60a67985bf50774907683e3d
- Reporting commit: See this file's Git history.

## Executive summary

The guided workspace lets an owner set mandatory requirements, review a timed plan and generate optional story ideas and dialogue locally. Unreal production stays disabled. The locomotion experiment isolated a mismatch between lateral animation and forward travel. Actor-specific forward clips sharply reduced measured level drift.

## Implemented features

| Component | Change | Status | Verification |
| --- | --- | --- | --- |
| Guided cinematic | Form-based structured plan, exact lines and optional local drafting | Review-only | API, frontend build and live 4B smoke |
| Locomotion | Compared original motion methods and actor-specific forward travel | Partial | New rendered comparisons and skinned contact evidence |
| Wardrobe | Identified compatible candidate footwear and clothing for both alternatives | Fit unverified | Skeleton and asset presence checks |
| Recovery | Added rejection coverage for a package changed during reopen | Tested | Backend regression |

## Testing and verification

222 backend tests and 43 subtests passed before the final movement-choice wording change. Eleven targeted tests passed after that change. Twenty-four frontend tests and a production build passed. The local model generated an original line and optional story ideas while preserving the supplied exact line and timing. The experimental prose-only extractor was not rerun.

## Performance

The native comparison decoded 588 frames, the actor-specific forward test decoded 336 frames, and the corrected slope test decoded 168 frames at 960 by 540 and 24 fps. The level peak after the forward correction was 1.47 cm for Mara and 3.89 cm for Isaiah against the 2 cm target. After correcting the slope sign, peak drift was 1.96 cm and 1.89 cm respectively. Isaiah still measured 4.92 cm penetration on level ground and 4.66 cm on the slope.

## Known problems

| Severity | Problem | Impact | Planned correction |
| --- | --- | --- | --- |
| High | Isaiah still slips and intersects the level floor | Body gate remains open | Refine actor-specific contact and foot alignment |
| High | Start, stop and turning evidence remains incomplete | Motion quality remains uncertified | Render and inspect matched transition clips |
| High | Wardrobe fit and cloth behavior remain unverified | Neither alternate is production ready | Test footwear and garments on the actual bodies |
| Medium | Native animation baking returned static pose samples despite visible playback | Native bake metrics are invalid | Correct bound component export before using it for scoring |

## Experimental integrations

Qwen 3.5 4B remains the preferred structured director. The guided interface supports local creative drafts without production execution. No new purchased assets, models, plugins, or services were used.

## Security and privacy

SANITIZATION PASS. Licensed assets, comparison images, footage, source code and detailed records remain private.

## Production readiness

NO-GO. Mara has a promising level contact result. No actor is certified for full motion and wardrobe, and independent owner approval remains pending. No new narrative cinematic was rendered.

## Next priorities

1. Verify slope and transition contact independently on both actors.
2. Fix Isaiah's remaining floor penetration and review wardrobe under motion.
3. Address listener coverage and render the acceptance short only after the movement gates pass.

## Questions for ChatGPT

1. Which independent evidence best separates true contact from a baking artifact?
2. How should retargeted source headings be verified before assigning route motion?
3. Which wardrobe tests establish that exact-skeleton compatibility also provides correct body fit?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
