# Room-derived generation workflow

## What was inspected

On 2026-11-18, the owner supplied a Lumina room and selected agent session as a workflow reference. Read-only inspection covered its saved creative/shot plan, successive boundary-analysis nodes, second-segment generation prompt and controls, and later candidate/input-verification chat records. The second-segment controls showed **video extension**, a bound first-segment video, **Seedance 2.5**, **720p**, **9s**, and an **adaptive** ratio label. The saved project plan and prompt requested 16:9. This inspection did not measure the resulting file's pixel dimensions or verify playback quality.

The observed prompt headings were Task, Continuation starting state, Overall style, Timeline and picture, and Unified requirements. Its 9-second local timeline used 0–2 / 2–5 / 5–8 / 8–9 second paragraphs, combining visible action, camera, sound, text and a final handoff. These intervals illustrate writing structure, not a reusable duration contract.

The room's production loop was: create a first segment → await its real output → analyze its final approximately 1.5 seconds → write the next segment from that boundary → connect the real predecessor and current references → read back the connections → submit → inspect → repeat. Later iterations selected replacement candidates for affected segments and explicitly verified their reference connections before generation.

Do not copy its private identifiers, footage, brand story, UI, characters or slogans into other projects. Its effects-only audio and English-only screen text were project choices. Some boundary notes suggested music despite the approved no-music plan; treat such suggestions as unapproved, not authoritative. The current approved screenplay/audio plan wins.

## Boundary analysis on the canvas

After each usable output, inspect the final approximately 1.5 seconds (or the entire clip if shorter) and save:

1. Source segment/output handle and revision, measured clip length, inspected time range.
2. Last clear frame: subjects, product state, position, gaze/contact and visible background.
3. Camera height/angle, direction/speed and final movement.
4. Lighting direction, palette and dominant material.
5. Occlusion/transformation carrier, position and coverage; explicitly absent planned objects.
6. Last completed line, continuing effects/ambience, and any unverified sound.
7. Proposed next opening and transition, clearly separate from the observations.

Use this note to update only the successor's opening and attachments while preserving the approved story. If the output materially missed a required action or bridge, repair it or request a targeted creative revision; do not quietly replace the story to match a failed render.

## Continuous main chain

Prefer base → inspected result → extension for an approved continuous sequence. A coherent visual carrier can link different settings: a foreground surface fills the frame, a camera push crosses it, and the next environment resolves from its texture or shape. Preserve the actual carrier and camera behavior at the join. This permits a designed cross-scene transition, not arbitrary cross-scene references.

Choose the segment lengths from the action and transition beats. Do not generate all dependent segments in parallel or draft their final opening states before their predecessors exist. Independent scenes can still proceed independently. Keep scene identity, chain identity, generation-unit identity and editorial-shot identity separate.

For a first segment, prepare a useful outgoing boundary. For a continuation, retain the actual incoming boundary before developing the next event. For the last segment, complete the approved ending rather than manufacturing another transition.

## Input-role verification before run

Create/save the node first, then read back prompt, mode, model, resolution, ratio, duration and connected input roles. A source-video attachment controls temporal continuation; product/character images control appearance; logo/UI references have only their declared visual role; role audio controls the declared voice/speech. Remove irrelevant or stale inputs from the affected node through supported operations.

The prompt text, canvas connections and actual submitted payload must agree. An edge drawn on the canvas alone does not prove an asset is ready or bound to the correct execution port. After successful verification, submit once and record the task ID. Reconcile unknown acceptance before retrying.

Use the five-section template in [shot-prompt-compiler.md](shot-prompt-compiler.md). All video routes, including retries, use Seedance 2.5 at 720p with 16:9 default under [model-routing.md](model-routing.md). Preserve existing approval gates and no-background-music behavior.
