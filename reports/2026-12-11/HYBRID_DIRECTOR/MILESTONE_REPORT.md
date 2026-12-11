# Hybrid director and original conversation preview

## Report metadata

- Date: 2026-12-11
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: b88142e5f9ea6267fbbb094a8dae84393d4c9335
- Reporting commit: See this document's Git history.

## Executive summary

The hybrid director generates creative treatments separately from strict production compilation. The private pipeline rendered a new two-character conversation from an independently generated screenplay.

## Implemented features

| Component | Change | Status | Verification |
| --- | --- | --- | --- |
| Director | Constrained creative generation and targeted schema correction | Implemented | Live 30-request benchmark |
| Production compiler | Resolves assets and preserves explicit creative constraints | Implemented | Strict validation |
| Cinematic preview | Rendered a second conversation with new speech, acting curves, and targeted fill | Technical evidence | Full decode and sampled frame review |
| Sequence recovery | Reopened a sealed editable sequence and stage after injected shutdown | Verified in one controlled run | Six audio cues, six camera cuts, facial and skeletal tracks, lighting and timeline length |
| Production mode | Acceptance gate remains open | Disabled | Separate human review required |

## Testing and verification

216 backend tests and 43 subtests passed. Thirty of 30 live cases passed the first attempt in the structured-constraint benchmark, with zero corrective retries. All checked requirements were preserved. The earlier 4B and 9B runs from prose passed 19 and 7 cases and preserved 4 and 7 respectively. This comparison measures the effect of supplying explicit requirements. The original dialogue preview came from a separate free-form creative request and does not establish a 100 percent free-form extraction rate.

## Performance

Warm local model median was 1.36 seconds, with 4,723 MiB peak sampled device VRAM. The 960 by 540 preview decoded all 660 frames at 24 fps. Camera processing took 46 seconds.

## Known problems

| Severity | Problem | Impact | Planned correction |
| --- | --- | --- | --- |
| High | Natural movement, stable foot contacts and garment deformation remain uncertified | Blocks activation | Execute matched contact and garment tests |
| High | Listener gesture visibility and physical lip closure remain incomplete | Blocks acting approval | Add unobstructed coverage and inspect close-ups |
| Medium | Uneven wide-shot lighting remains | Reduces consistency | Compare fill settings in a matched lighting trial |

## Experimental integrations

This remains a private Unreal preview. The 27B timeout was not retested. No external inference service or additional model download was needed.

## Security and privacy

SANITIZATION PASS. Licensed assets, images, footage, raw diagnostics and source files remain private.

## Production readiness

NO-GO. Owner approval, motion, wardrobe, and independent facial-quality certification remain open. The 60-second cinematic remains gated.

## Next priorities

1. Obtain independent review of both actors and measure visible acting defects.
2. Complete matched level and slope contact tests and garment motion review.
3. Expand controlled sequence recovery coverage before enabling production.

## Questions for ChatGPT

1. How should explicit owner constraints be represented independently of open-ended creative intent?
2. Which review shots best expose subtle listener actions without changing the creative camera plan?
3. Which audio, timeline, and stage assertions best detect an incomplete recovery?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
