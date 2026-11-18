# Seedance 2.5 generation and continuation routing

## Fixed video configuration

Every new video, native extension, reroll and repair MUST use **Seedance 2.5 at native 720p**. Default aspect ratio is **16:9** (normally 1280×720). An explicit user aspect-ratio choice may override the ratio only. No legacy 2.0 route, automatic model fallback, native 1080p generation followed by resizing, or quality upgrade is permitted under this configuration. If the exact model/resolution/mode is unavailable, save the affected checkpoint and report the capability blocker.

Read the actual native schema; resolve the exposed model identifier, resolution enum, aspect-ratio control, operation, duration and input ports. Set real controls as well as prompt text. Read the saved node back before execution, then inspect returned media metadata. An extension UI may display “adaptive”: accept it only when supported inheritance from the actual source is established and that source has the approved ratio; verify the returned ratio. Do not guess an enum named “16:9” if the tool uses a different schema.

Still-image and character-sheet settings are independent; the mandatory 720p rule concerns video generation. Default final export is also 720p in the approved ratio, without claiming upscaled media was generated at higher resolution.

## Choose a narrative segment and a handoff

Use the room-derived process in [room-generation-flow.md](room-generation-flow.md). A production unit is an executable narrative segment, not necessarily a whole scene or a single camera cut. Preserve scene IDs and shot coverage while selecting boundaries at completed actions, reactions or planned visual transitions.

| Situation | Route |
|---|---|
| First segment or independent scene with no visual bridge | Base generation with its current references |
| Following action in the same continuous scene | Native extension from the immediately preceding ready output |
| Approved continuous transformation/occlusion into another setting | Native extension across the visual bridge; retain both scene IDs and a shared chain ID |
| Unrelated location/time reset or an intended hard cut | Independent base; no prior-scene source video |

The reference room used an 8-second first-segment plan and a 9-second second extension. Its visible splice listed approximately 8.06 / 9 / 10 / 12 / 11 seconds. These illustrate beat-based segmentation, not provider duration limits or a mandatory five-part story. **Do not force every scene ≤30s into one request or fill a first segment to 30s.** A short coherent scene may use one request if supported; a longer or transformation-heavy scene may need several approved segments even below 30s. Check the current base and extension contracts separately.

Derive total duration from the approved script and measured speech/actions. Honor explicit runtime constraints; do not round all films to preset lengths. Preserve readable jokes and handoffs without cutting words or adding filler.

## Sequential execution

Generate the base, observe it to a real playable output, and inspect its final approximately 1.5 seconds before writing the next extension's opening. Record actual state and a boundary-analysis revision. For planned later segments, the G5 table may hold a provisional opening; replace it with observed predecessor details before dispatch. Material changes to the approved story require targeted review; boundary adjustments that preserve it do not need a repeated generic approval.

Bind the actual immediately preceding output through the native source-video port first, then only relevant current images/audio. Begin the task section with “续写这个@视频”, resolving the mention to that real attachment. A reference film, text label, planned output or stale discarded candidate cannot serve as the predecessor.

A different scene is eligible for extension only when the approved bridge specifies its carrier, camera continuity and transformation, and the real predecessor ending supports them. Otherwise use a new base or repair the missing boundary. Do not invent a bridge merely to keep a chain alive.

Record actual source ID/revision, boundary analysis, covered rows, local added-span timing, global offset, native settings, accepted job ID, and whether the returned result is cumulative or extension-only. Inspect and trim repeated prefixes when assembling; never duplicate the original base.

## Audio and recovery

Enable actual supported audio generation for approved dialogue/effects. Preserve exact speaker/voice assignments and no-background-music requirements. Effects-only is a project choice; it does not remove scripted speech from other projects. Run [r2v-audio.md](r2v-audio.md) on every actual attached audio list; video length is separate from audio-reference length.

Inspect node inputs and settings before run; task acceptance is distinct from output readiness. Reconcile uncertain submission before retry. Fix only failed segments and actual dependents, reanalyzing a replacement ending before extending it. Keep prior usable candidates and record which one the current chain uses. All outputs still require technical QC and existing G6/G8 review.
