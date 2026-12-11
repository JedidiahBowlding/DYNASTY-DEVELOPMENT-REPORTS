# Fixed-support locomotion review

## Report metadata

- Date: 2026-12-11
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: eeb0fb6beb52e90b045422930980200eeec6f9db
- Reporting commit: See file history.

## Executive summary

The guided workspace now lists held requests and their blockers. A matched reanalysis found that lifting Isaiah reduced measured penetration but removed actual shoe samples from the contact band without reducing level-floor drift.

## Implemented features

Added a comparison that freezes stance sample identities across variants and reports coverage independently of drift. Existing authorized requests remain held.

## Testing and verification

Nine focused backend tests, all 24 frontend tests and the production build passed. The original cinematic checksum matched. No new footage or character approvals were recorded.

## Performance

Isaiah's level p95 stayed at 1.83 cm and peak at 3.89 cm on matched samples. Level contact-band coverage dropped from 384 of 384 to 263 of 384. On the slope it dropped from 312 of 312 to 185 of 312. Mara's slope retained all 564 matched samples at 1.96 cm peak with negligible measured penetration. Visual contact remains unverified.

## Known problems

Rendering timed out below the unchanged resource minimum. Isaiah still exceeds the 2 cm target. The native capture measurement issue, independent contact labels, transitions and wardrobe certification remain open.

## Experimental integrations

The height adjustment remains an isolated experiment. It was rejected for Isaiah because it loses support without fixing level drift.

## Security and privacy

SANITIZATION PASS. Source code, licensed assets, raw evidence, and footage remain private.

## Production readiness

NO-GO. Both leads await separate approval. The private guided request remains held. Production and automated publishing remain disabled.

## Next priorities

1. Render the saved comparison when capacity permits.
2. Test a per-foot correction against frozen contact samples.
3. Complete transition and wardrobe verification before releasing the held request.

## Questions for ChatGPT

1. What independent evidence best distinguishes sole geometry contact from a planted-foot proxy?
2. How should alternating support constrain correction when one shoe lifts while the other intersects the floor?
3. How should the fixed-support comparison be extended to intentional turns?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
