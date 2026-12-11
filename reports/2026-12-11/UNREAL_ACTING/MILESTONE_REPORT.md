# Creative requirements and conversation acting

## Report metadata

- Date: 2026-12-11
- Milestone: Explicit creative requirements and conversation acting
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: ee4563e739feda8f186c563ebe371cdf8873b51e
- Reporting commit: available in this file's Git history

## Executive summary

The director can compare explicitly supplied story beats against an AI proposal before technical resolution. The conversation experiment added separate speaker and listener facial cues using the same recorded dialogue and scene timing. Production certification remains open.

## Implemented features

| Component | Change | Status | Verification |
| --- | --- | --- | --- |
| Creative planning | Reject changed required lines, actor assignments, movements, timing and framing before execution | Implemented | Regression passes |
| Conversational acting | Authored independent facial reactions and new reaction views | Private preview | Visual review required |
| Cinematic lighting | Tested a consistent exposure adjustment across camera cuts | Private preview | Matched evidence retained privately |
| Live capture recovery | Recovered two newly recorded skeletal takes after a controlled Unreal shutdown failure | Verified in one test | Matching receipt and fresh Unreal reopening |
| Production | Activation remains disabled | NO-GO | Milestone A open |

## Testing and verification

215 backend tests and 43 subtests passed. Larger-model comparison uses the same strict test criteria as the prior baseline. A live Unreal test recovered two new 16.875-second skeletal takes and a transform trace after a controlled abnormal exit. Full sequence recovery, body and wardrobe certification, and separate owner acceptance remain open.

## Performance

The revised preview fully decoded at 960 by 540, 24 fps and 638 frames. Decoded audio matched the baseline exactly. Camera processing took 86 seconds and peak sampled device VRAM was 9,626 MiB. The exposure trial improved highlights on one actor and darkened the other too much.

## Known problems

| Severity | Problem | Impact | Planned correction |
| --- | --- | --- | --- |
| High | Physical lip closure and natural body reactions remain open | Acting certification incomplete | Review phoneme checkpoints and add verified motion assets |
| High | Contact and wardrobe tests remain pending | Production activation blocked | Run the matched motion and garment tests |
| High | Full sequence recovery remains open | Production reliability gate pending | Extend the verified skeletal recovery case to complete shot state |

## Experimental integrations

The 9B model admitted 7 of 30 requests at first attempt and preserved the checked creative requirements in all seven. The 4B baseline admitted 19 of 30 and preserved four. Bounded corrections added no admissions. Median request times were 21.40 and 4.70 seconds, respectively. The 9B peak sampled device VRAM was 7,302 MiB. The 27B run was halted after three consecutive 90-second timeouts without a proposal. It remains unqualified. No external inference or new model downloads were used.

## Security and privacy

SANITIZATION PASS. Licensed assets, private footage, comparison images, execution records and source content remain in private storage.

## Production readiness

NO-GO. Character approvals remain separate for Mara and Isaiah. Milestone A remains open and the longer cinematic is gated on visual acceptance.

## Next priorities

1. Review rendered reactions, exposure and speech seams with the owner.
2. Repeat acting in a separate original conversation and test compatible gestures and weight shifts.
3. Finish contact, garment and full-sequence recovery certification.

## Questions for ChatGPT

1. Which acceptance measurements best separate exact instructions from creative dialogue quality?
2. How should an eye-contact test separate physical gaze direction from a convincing reaction?
3. Which contact and cloth evidence should block moving to a longer scene?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
