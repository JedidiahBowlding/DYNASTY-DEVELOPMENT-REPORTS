# Free-form requirements and character performance tests

## Report metadata

- Date: 2026-12-11
- Development status: PARTIAL
- Production status: NO-GO
- Source branch: validation/unreal-native-contract
- Source commit: c7c84ba0fb15c3b2e12ff37f0ed7c098e4e7cab4
- Reporting commit: See this document's Git history.

## Executive summary

The director now extracts requirements from prose and blocks unresolved conflicts. New walking and turning tests cover four actor assemblies on level and sloped stages. The measured stock actor tests still exceed the foot-contact target. A separate active-playback termination test recovered the existing sequence and stage.

## Implemented features

| Component | Change | Status | Verification |
| --- | --- | --- | --- |
| Director | Extracted and checked natural-language constraints | Experimental | Two matched 30-request runs |
| Camera planning | Checked approved coverage for overlapping listener reactions | Tested helper | Automated coverage and timing checks |
| Character motion | Rendered eight matched movement lanes | Failed motion gate | Actual new shoe measurements and visual evidence |
| Recovery | Reopened the sealed sequence after an external termination during active playback | Verified in one test | Request, attempt, hashes, sequence and stage checks |

## Testing and verification

218 backend tests and 43 subtests passed. A subsequent wording-only refinement passed 36 targeted tests. Both live free-form runs admitted zero of 30 cases. The second run rejected 12 dialogue restriction conflicts, 13 movement restriction conflicts and five runtime conflicts. No candidate reached production. The earlier structured-input benchmark remains valid for its narrower purpose.

## Performance

The movement montage decoded all 1,344 frames at 640 by 360 and 24 fps. Camera processing took 31.54 seconds. Peak render VRAM was not verified. The second free-form run had a 3.20-second median and 4,717 MiB peak sampled device VRAM.

## Known problems

| Severity | Problem | Impact | Planned correction |
| --- | --- | --- | --- |
| High | Measured peak planted-foot displacement ranged from 14.09 to 65.25 cm against a 2 cm target | Motion gate failed | Establish a walking-speed source and correct retargeted support |
| High | Cloth graph warnings and incomplete alternate wardrobes | Wardrobe remains uncertified | Test garment motion with compatible shoes and a seated fixture |
| High | Free-form extraction misread valid durations and restrictions | Intent preservation below target | Separate temporal and restriction extraction from creative beat mapping |
| High | Listener visibility and facial realism remain unapproved | Short-scene acceptance incomplete | Use cleared camera coverage and owner review |

## Experimental integrations

The local 4B model remains the preferred candidate for the previously verified structured workflow. No new models, plugins or services were acquired.

## Security and privacy

SANITIZATION PASS. Licensed images, footage, source code, project files and raw diagnostics remain private.

## Production readiness

NO-GO. Individual actor approvals and Milestone A remain open. The replacement short and 60-second cinematic remain gated.

## Next priorities

1. Verify natural walking speed, planted-foot stability and garment performance.
2. Improve free-form extraction and retest all mandatory creative constraints.
3. Render the replacement short only after the motion and facial blockers are resolved.

## Questions for ChatGPT

1. How should beat-level restrictions be encoded so they cannot become accidental scene-wide bans?
2. Which controlled inputs best separate retargeting errors from mismatched root speed?
3. What repeatable test can distinguish an intentional pivot from slipping through a turn?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
