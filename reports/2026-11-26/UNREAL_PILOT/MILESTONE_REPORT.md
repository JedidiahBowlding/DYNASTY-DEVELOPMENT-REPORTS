# Milestone report

## Report metadata

Unreal graphics pilot setup and stage validation, 2026-11-26. PARTIAL. Dynasty source baseline 83c16b56d4b1faf951a2d8bd28f96d45065e85cb.

## Executive summary

Unreal Engine 5.8.4 launched the isolated pilot. The stock digital actor opened in the character editor. A chair stage and camera sequence were created. Epic sign-in succeeded. The stock rig and textures were recovered in a separate editor copy, but complete character assembly failed.

## Implemented features

Saved an editable stock character, imported eight reference meshes, and built a 24 fps chair test sequence and render preset.

## Testing and verification

A Blender comparison baseline exists. Unreal verified the imported chair dimensions and displayed the stock character in its editor preview. The preassembled stock MetaHuman rendered in the vendor cinematic. Visual inspection confirmed visible skin, eyes, hair and hands with the sample control graphics. A separate portrait stage produced front, three-quarter, and close-up renders of the stock sample character. The first close-up was overexposed and soft. Revised exposure, focus, and framing made the face and groom readable. The same stock actor rendered a four-second sit, hold, and rise in locked side and three-quarter views. Both 96-frame exports decoded completely at 24 fps. Visual sampling covered the full movement. The owner responded positively to the chair preview and requested the office pilot. The 12-second office benchmark uses two stock stand-ins, includes an entrance walk, a sit, a locally solved dialogue close-up, and a listener reaction. A private, editable character likeness candidate was saved and rendered in three controlled local preview views. Character likeness and formal production acceptance remain pending.

## Performance

The empty chair stage rendered one 960 by 540 frame through Movie Render Queue on the RTX 4070 Ti SUPER. Process wall time was 53.10 seconds including startup. Peak sampled GPU-wide memory was 3127 MiB. The frame was overexposed and qualifies only as a render-path check. The preassembled sample rendered one 960 by 540 frame in 66.84 seconds including startup, with 6562 MiB peak sampled GPU-wide memory. Each of the three portrait frames was rendered at 960 by 540. Startup-inclusive wall time ranged from 21.83 to 22.60 seconds and peak sampled GPU-wide memory reached 5694 MiB. The revised chair views rendered in 22.32 and 22.78 seconds, with peak sampled GPU-wide memory of 5112 and 5151 MiB, respectively. The final office pilot rendered all 288 frames at 960 by 540 and 24 fps in 32.24 seconds, with 14599 MiB peak sampled GPU-wide use. The video and audio streams decoded completely. The local facial solve took 1.48 seconds. Audio placement was measured separately from phoneme accuracy. The walk revision rerendered and fully decoded all 288 frames in a 12-second cut. Render wall time was 34.01 seconds and sampled peak GPU-wide memory was 7057 MiB for that run. The runs had different GPU load and are not a memory optimization comparison.

## Known problems

The initial character assembly failed during texture baking. A separate editor retry reopened the rigged stock asset with textures, but failed while compiling facial controls. The Optimized path reproduced the same facial control errors in a fresh output folder and saved no assembled assets. Fab sign-in completed and the preassembled sample downloaded. An isolated copy was inventoried successfully in Unreal 5.8.4, including the authored sequence and Control Rig assets. The original pilot portrait frames are invalid. The sample render establishes a separate working path for an assembled character. The chair test uses skeletal animation editable in Sequencer after direct Control Rig authoring failed. The hold looks stiff and weight transfer is limited. Shoe, seat, and wardrobe collision clearance remain unmeasured. The first office render exposed a head-to-body separation during speech. A revised render aligned the facial animation with the seated body and showed mouth, brow, and eyelid movement. The owner flagged the original walk as awkward. The revised entrance uses a shorter forward walk paced against sampled foot movement and cuts into the sit instead of showing the unsupported turn. The owner approved the revised walk and edit into the sit and reported that the turn and chair contact looked good. This records visual feedback on the pilot cut. The cut skips the continuous turn, and foot and chair contact have not been measured on the rendered character. Chair contact, listener acting, and phoneme-level timing need separate assessment. Matched previews confirm a deeper skin tone, subtler lip color, and working dark wardrobe and groom settings. Three stock hairstyles were compared. The selected interim swept style leaves the face visible but still differs from the intended braided crown. The owner approved keeping the face baseline. A separate static portrait now tests a custom braided crown, earrings, and a fitted blazer. Revised previews improved shoulder coverage, but collar shape, armhole intersections, and scalp gaps remain visible. The owner rejected the first custom hairstyle. Two revised crowns rendered successfully. The latest uses wider swept plaits and better temple coverage, with stiff detail and small gaps still visible. The owner requested better wardrobe. Three tailored variants were rendered under matched portrait settings. The latest dark lining improved visible coverage. Collar edges and stiff shoulders remain. A neutral-pose collision estimate worsened despite the improved coverage, so the fitted outfit remains unapproved. The pilot imported two free third-party parametric outfits into separate editable candidates. The office blouse shows cleaner neutral-pose tailoring. The casual outfit includes a jacket, trousers, shoes, and bag. Animated fit, final review, and a matching office bottom remain open. Hair review remains pending. One intermediate editor run exited with an error after producing the previews. Subsequent renders completed. The preview has not been approved for animation. The prior Dynasty chair-support and garment-fit blockers remain.

## Experimental integrations

Unreal Engine and a reference MetaHuman are under evaluation in an isolated project. Rendering quality and motion contact will be judged separately.

**Office wardrobe fit trial**

The local Unreal editor rendered three private views of the free blouse paired with sample trousers on the likeness candidate. Visual inspection of the full-length view showed severe body penetration at the thighs and lower legs. The pairing failed neutral fit. Walking, turning and sitting fit remain unverified. A matching full outfit or trousers fitted to the candidate body are the next test. Production adoption remains NO-GO.

**Office wardrobe refit**

A body-specific trouser refit removed the obvious thigh and lower-leg clipping in a matched neutral view. A rest-pose surface estimate found no remaining garment vertices below the sampled body surface, but this does not measure cloth behavior during motion. The waistband still needs refinement, and the preview is barefoot. The skinned garment imported. The chair pose did not change the candidate knee position in the editor preview, so the trial could not establish animated fit. A compatible assembled actor or retargeted pose is required for that test.

**Seated wardrobe check**

Enabling editor animation updates let the existing chair pose evaluate on the likeness body. The left knee moved about 15.3 cm relative to neutral. In the seated render, the trousers bent with the legs but clipped at the thighs. The blouse remained in its neutral pose as the hands moved. The outfit fails the seated fit check. The next test needs an outfit bound to the animated actor and a check across the entire chair sequence.

**Seated refit and cloth binding**

A second private render tested added upper-thigh ease and direct binding of the blouse to the moving body. Visible thigh clipping decreased but remained near both knees. The blouse still stayed in its standing pose. A separate simulation-enabled attempt failed the body pose verification and produced no comparable render. The outfit remains rejected. Further changes require an animated actor with a verified wardrobe binding and a pose-aware fitting pass.

**Skeletal wardrobe comparison**

A replacement skeletal button-down followed the shoulders and arms. Transferring skin weights from the likeness body to the trousers removed the visible knee and thigh clipping in the inspected front samples. Unreal captured standing, descending, seated and rising poses with the same chair fixture. The final candidate still has a dark collar gap, visible toe clipping, and a waistband that needs refinement. These are sampled poses. The owner clarified that the current wardrobe preview looks good. This candidate will be used for the full motion test. The prior face candidate and motion assets remain available. Continuous animation, chair contact measurements, and visual approval remain pending.

**Continuous wardrobe review**

Unreal rendered a paired front and locked side view. The private review export is 1080 by 720 at 24 fps, with 96 frames and a successful full decode. The original evaluated motion sat and held. The review reverses the rendered descent for the return to standing, which exercises garment deformation but does not validate stand-up acting. A second editor run did not evaluate the pose. Inspection of selected exported frames showed the crown and earrings separating during the transition, with collar and shoe fit issues still present. Seat and floor contact were not measured. The candidate stays in the pilot.

**Hair and earring attachment retest**

The revised Unreal test updated the crown and earrings against the evaluated head pose before each capture. The paired export fully decoded at 1080 by 720, 24 fps, and 96 frames. Inspected side frames show the crown and earrings following the head during the descent, seated hold, and return. The return still reverses the descent for fitting purposes. Footwear, collar and chair contact remain open.

**Forward stand-up and clearance retest**

The chair action was copied to the likeness skeleton and rendered from locked front and side views. The four-second, 96-frame export at 24 fps decoded completely. The pelvis returned to its starting height as the forward rise played. A shoe fit adjustment reduced visible toe clipping in the inspected frames. The collar opening remains visible. The seat surface height and body landmarks were logged, but these do not certify shoe or seat mesh contact. The clip remains private for review.

**Wardrobe colorways**

Five material pairings rendered on the same shirt and trousers under matched lighting and framing. The private sheet is ready for color selection. This was a neutral-pose material comparison. Animated validation remains pending.

**Season cast likeness pass**

The existing season cast references were used to create local editable MetaHuman candidates for 18 additional characters. The refined pass produced 54 front, three-quarter, and close-up renders. All candidate files and corresponding reference checksums were verified. Private comparison sheets exposed mismatches in face shape, skin, hair, and age cues. Three candidates received an additional alternate-base pass after comparison. The preview garments use character-specific colors and still need fitted costumes. Owner likeness approval, assembled rig tests, and performance validation remain open.

**Cast shooting rig check**

All 19 local candidates loaded body and face skeletal meshes. None was initially eligible for cinematic assembly. Approved processing for one lead actor completed the rig and texture prerequisites. Unreal then failed to compile two facial Control Rigs and saved no assembled actor Blueprint. The rigged character reopened in a fresh session and exported both skeletal meshes and rig data. A local dialogue solve exported a 1.77-second facial animation against the recovered mesh. Combined body and facial playback on an assembled actor remains unverified. The cast is not cleared for shooting.

**Sequencer shooting test**

The lead actor's exported body and face meshes were placed on separate editable animation tracks. Two Movie Render Queue jobs each rendered 48 frames at 24 fps and both private exports fully decoded. Peak sampled GPU memory was 8,863 MiB. The torso pose changed. The inspected frames showed little mouth movement, including after testing the existing facial post-process. The exported meshes displayed diagnostic materials. A saved sequence and valid export did not satisfy shooting acceptance.

**Head and neck alignment check**

The split meshes shared the same head and neck joint positions at rest. A combined mesh rendered with a continuous neck in the inspected frames. It lacks the jaw joint used for facial animation, so this is body-only evidence. The combined preview decoded all 48 frames. A full facial rig with continuous neck deformation remains a release blocker.

**Shared head pose and dialogue test**

A private 48-frame Unreal render tested a shared torso and head motion with a jaw track derived from the actual dialogue solve. The full-chain variant visibly misplaced the face. The reduced version improved head placement and showed small jaw and head changes. Diagnostic materials and the upper-neck transition still limit visual acceptance. The jaw-only mapping does not verify full lip articulation. The test decoded successfully, and the rig remains outside production.

**Cast rig recovery**

The lead actor's generated Blueprint and baked meshes were recovered after the assembly diagnostics. The first assembled-actor playback did not produce a usable close-up. A separate Sequencer test using the baked meshes, fitted preview clothing, and groom rendered visible mouth and eyelid movement with a standing body track. Forty-eight frames decoded at 24 fps. This is close-up evidence, and full-body movement and owner visual approval remain pending. A second actor reproduced visible dialogue and eyelid animation after a collar alignment check. Both private clips decoded all 48 frames. At the reporting checkpoint, 12 of 18 additional candidates had completed rig and texture preparation. A bounded local assembly and render queue is running, with visual review and shooting acceptance tracked separately.

**Neck alignment retest**

Owner review flagged the neck alignment on a lead actor. A new three-quarter take kept the head at the rig origin and lowered only the preview garment. The 48-frame export decoded successfully. Facial motion persisted, but the collar still crowds the neck and a sleeve edge shows a fit defect. The take remains open for correction.

## Security and privacy

SANITIZATION PASS. Private character files and reference images remain private.

## Production readiness

NO-GO for a pipeline switch. Comparative evidence and owner review are pending.

## Next priorities

1. Review the office pilot as a graphics, body motion, and dialogue benchmark.
2. Compare a likeness candidate against the approved private references.
3. Measure shoe, seat, and garment clearance and compare the facial solve to independently labeled dialogue timing.

## Questions for ChatGPT

1. What comparison would isolate character quality from lighting?
2. What render settings make GPU timing comparable?
3. What evidence is needed to evaluate the seated transition?

## Developer declaration

I have separated verified results from assumptions, disclosed known failures, and excluded private source code and sensitive information.
