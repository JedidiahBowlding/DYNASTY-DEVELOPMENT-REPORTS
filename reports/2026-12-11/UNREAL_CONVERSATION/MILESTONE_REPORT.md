# Two-character conversation technical preview

## Report metadata

- Date: 2026-12-11
- Milestone: Original dialogue and two-character conversation
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: 621a3f681a820ee5df734b4da3aeca95f217231d
- Pull request: none for this session
- Reporting commit: available in this file's Git history

## Executive summary

One validated private request produced a 26.58-second Unreal preview using both recurring actors, six original spoken lines, new facial animations, and seven camera sections. The test exercised repeatable facial correction and audio assembly. Character acting and visual acceptance remain open.

## Implemented features

| Component | Change | Status | Verification |
| --- | --- | --- | --- |
| Unreal preview | Generated new dialogue, animation, editable sequence and assembled video | Technical preview | Full decode and sampled frame review |
| Facial dialogue | Applied the existing actor-specific closure correction to six original lines and verified audio-to-animation provenance | Technical evidence | 32 of 32 sampled consonant midpoints met the curve threshold |
| Acting | Alternating speaker coverage with existing standing idles | Partial | Gaze stayed flat; directed listener acting is pending |
| Production activation | Retained certification hold | Disabled | No production release |

## Testing and verification

212 backend tests and 43 subtests passed. No new frontend execution was recorded. Source-audio placement matched all six authored cues on a 0.5 ms sampling grid. That verifies placement only. Visual checkpoint review found residual lip gaps and seams. Human acceptance is pending. Live skeletal crash recovery and the matched locomotion and wardrobe matrices were not completed in this session.

## Performance

Measured 638 decoded frames at 960 by 540 and 24 fps, with no detected black intervals. Camera processing took approximately 46 seconds. Peak sampled total device memory was 9,449 MiB during the render window.

## Known problems

| Severity | Problem | Impact | Planned Correction |
| --- | --- | --- | --- |
| High | Gaze, directed listening and physical lip closure remain incomplete | Conversation quality cannot be certified | Author listening beats and verify sampled seams in rendered close-ups |
| High | Locomotion and wardrobe certification remain open | Production activation blocked | Verify contact and execute matched wardrobe tests |
| High | Live skeletal recovery remains unverified | Recovery gate open | Verify a fresh process can recover exact saved artifacts |
| Medium | Harsh opening-shot highlights | Reduced facial readability | Rebalance lighting in a separate comparison |

## Experimental integrations

The Unreal workflow remains a validation preview. The rendered preview used a fixed original scene brief. In a separate live benchmark, the local 4B model passed strict validation on 19 of 30 requests at first attempt. Bounded correction added no passes. Four plans preserved all checked creative requirements. The 95 percent target failed. Larger models were not tested in this session.

## Security and privacy

SANITIZATION PASS. The report contains aggregate evidence only. Licensed assets, images, footage and raw records remain private.

## Production readiness

NO-GO. Render integrity and source-audio placement passed technical checks. Facial acting, motion, wardrobe, live recovery and owner approval remain open. The longer cinematic stays gated on short-scene acceptance.

## Next priorities

1. Render matched listener reactions and verify gaze, blinks and pauses in both actors.
2. Resolve residual lip seams and perform independent visual review on the same voice recordings.
3. Complete remaining locomotion, wardrobe and recovery evidence before enabling production.

## Questions for ChatGPT

1. What visual protocol best distinguishes a true lip gap from a dark lip seam at this resolution?
2. How should gaze shifts, blinks and pauses be evaluated independently of the speech solver?
3. What is the smallest render comparison that separates wardrobe graph warnings from visible defects?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
