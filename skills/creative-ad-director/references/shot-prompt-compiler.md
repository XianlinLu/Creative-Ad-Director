# Compile the approved table into executable video prompts

Read [room-generation-flow.md](room-generation-flow.md) and [model-routing.md](model-routing.md) before dispatch. Use the observed room's five-section writing structure with original project content. Localize section labels to the project language; the canonical Chinese headings below show the structure. Keep supplied dialogue and requested on-screen language exact.

## Resolve rows and timing

Retain source scene/shot/line IDs, approved actions, camera, identities, props, product states, sound and rhythm-map beats. Segment by narrative handoff and actual native duration support. Several shots can share a unit; a scene may also span several units. A designed continuous transformation can cross scene IDs under a shared chain; an unrelated reset cannot.

Measure exact final speech where present; allocate actions, pauses and reactions before rounding provider request intervals. Each request starts at local 0, has continuous positive intervals and ends at its requested added duration. Keep global offsets and frame-precise editorial ranges separately. Never compress measured words or reaction holds to fit integer timing.

## Required five-section prompt

### 【任务】 / Task

State base or extension, segment purpose, scene/unit IDs, covered approved rows and requested duration. Extension text starts with **“续写这个@视频”**, mapped to the immediately preceding real video input, then explains that only the next span is added. A base has no pretend predecessor.

State **Seedance 2.5, 720p, default 16:9**, plus the actual approved ratio if overridden. These must also be set in native controls. Specify output-language policy and the exact approved on-screen strings or “no generated text”. Assign reference roles clearly (identity/product appearance, voice, transition source, logo design, interface layout); a layout screenshot is not a subject identity reference.

### 【接续起点】 / Continuation starting state

For an extension, describe the inspected final approximately 1.5 seconds: subject/product pose, positions, camera angle/direction/speed, light and palette, occluding shape and coverage, remaining action, last complete speech and verified sound. Distinguish observed facts from proposed transition design.

The first extension moment preserves this actual state before the next event starts. Do not describe an object that was planned but is absent from the output. For a base, use 【起始画面】 / Opening frame and specify its own approved setup.

### 【整体风格】 / Overall style

Describe medium, setting, light, color, material, camera behavior, comic tone and visual continuity in concrete terms. Repeat native 720p and the approved ratio. State the approved sound mode: exact scripted dialogue/VO plus effects, or effects-only when specified. No background music.

### 【时间线与画面】 / Timeline and picture

Write consecutive local intervals, each as a complete staged paragraph. Each paragraph integrates:
- visible initial state and specific subject/product action;
- shot size, camera movement/direction and composition;
- cause, response, joke/reveal and readable consequence;
- exact speaker-labeled dialogue or explicit no speech, applicable audible effects/ambience;
- exact text and timing only when approved for generation;
- end state and the handoff to the next interval.

Avoid a list of abstract adjectives or separate disconnected slogans. Resolve alternative actions/cameras into one executable choice before submission. Preserve the approved product and performance boundaries.

The last interval deliberately lands on a usable boundary: a completed pose/result or a specified occlusion/transformation carrier for the next segment. Final segments instead land on the approved ending/CTA hold.

### 【统一要求】 / Unified requirements

Specify identity/product consistency, exact text spelling, sound exclusions, required action clarity, allowed transformations and ending requirements. Keep the scope of a prohibition precise: preserve approved brand marks rather than copying the reference room's project-specific “no real logo” rule. Mission-critical labels, prices and CTA microtext remain editable overlays unless explicitly approved otherwise.

For speech units include: “Audio on. Render the exact approved dialogue/narration with bound voices; preserve lip sync, pauses, effects and ambience. No background music, BGM, score, musical stings or soundtrack bed. No added words or singing unless scripted.”
For effects-only units include: “No dialogue or narration; only the approved effects and ambience, no music.” Do not mix these contradictory sound modes.

## Fill-in template

This is an authoring template, not a native payload; replace all placeholders before saving:

```text
【任务】
[Base generation / 续写这个@视频 with real attachment].
Segment [ID], approved rows [IDs], add [N] seconds.
Seedance 2.5; 720p; [approved ratio, default 16:9].
Reference roles: [actual bindings and their roles].
On-screen language and permitted text: [exact approved scope].

【接续起点】 (base: 【起始画面】)
[Actual preceding end state or independent opening setup.]
[Observed camera/light/product/action/sound; no invented missing objects.]

【整体风格】
[Concrete approved visual treatment and sound mode.]

【时间线与画面】
0–[a]s: [Opening continuity, action, camera, words/effects, resulting state.]
[a]–[b]s: [Development and reaction, with readable reveal.]
[b]–[N]s: [Payoff and exact outgoing boundary or ending hold.]

【统一要求】
[Identity/product/text constraints, no BGM, voice/lip-sync requirements,
explicit boundary and no repetition of the predecessor.]
```

## Save → inspect → execute

Save the complete prompt and create/update the real native node. Read it back: exact Seedance 2.5, native 720p, approved ratio/inheritance, base/extension mode, supported duration, actual predecessor and current image/audio references, correct audio mode. Validate input readiness and audio budgets before run. Only then submit and record the accepted task ID.

After a real output, inspect picture/audio and create the boundary note for its successor. A changed ending invalidates dependent openings and attachments; recompile those only. Keep current scene tables and chain index on the canvas with full prompts, real output slots and lifecycle status. Do not replace missing bindings with typed @mentions or ask the user to manually transfer generated asset IDs.
