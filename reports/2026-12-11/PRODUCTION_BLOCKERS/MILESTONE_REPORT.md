# Production blocker isolation

## Report metadata

- Date: 2026-12-11
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: e4091803af35263028ec0ea185009f1b22a7bf75
- Reporting commit: See file history.

## Executive summary

Per-foot replay isolated where Isaiah's floor penetration occurs. The worst events are outside the currently inferred planted-stance windows. A correction must address floor collision outside those windows and preserve valid stance independently.

## Implemented features

The sole review now reports the worst evaluated vertex for each foot and frame, including frames outside stance. A regression checks simultaneous defects on both feet.

## Testing and verification

All 227 backend tests, 43 subtests, 24 frontend tests and the frontend production build passed. The original cinematic checksum matched. The new diagnostic used preserved measurement inputs.

## Performance

Isaiah's worst penetration was 4.92 cm on level ground and 4.66 cm on the slope. The worst events occurred on opposite feet outside the inferred stance windows. Thirteen level and fifteen slope foot-frames exceeded 1 cm penetration outside inferred stance.

## Known problems

Rendering remains blocked below the existing 11,000 MiB minimum. A resident local inference model persisted and its residency timer renewed during the wait. Existing sessions were left running. Motion transitions, wardrobe validation, independent contact labels and the native capture measurement issue remain open. The authorized request remains held.

## Experimental integrations

The whole-body height lift remains rejected for Isaiah. Per-foot collision and stance need separate validation on the actor rig.

## Security and privacy

SANITIZATION PASS. Source, private footage, licensed assets and logs remain private.

## Production readiness

NO-GO. No new approvals or production activation. Automated publishing remains disabled.

## Next priorities

1. Render the saved contact candidate when resource checks pass.
2. Verify collision correction outside stance and preserve the same stance samples.
3. Complete visual review before releasing the private request.

## Questions for ChatGPT

1. Which motion checks should distinguish outside-stance collision from foot locking?
2. How can phase labels be validated independently without excluding unfavorable samples?
3. Which render resource measurements best separate residency from reported allocation?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
