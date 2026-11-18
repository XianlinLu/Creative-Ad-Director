# Creative Ad Director

[简体中文](README.zh-CN.md)

Version **2.6.2** adopts the inspected Lumina room’s segment-by-segment video workflow and five-section prompts. Every video generation, extension and repair uses **Seedance 2.5 at native 720p**, with **16:9 default ratio**. It preserves reference pacing, native reviews, approved dialogue/effects and no background music.

Generate the first narrative segment, inspect its actual final approximately 1.5 seconds, then write and extend the next segment from that observed boundary. Read back node inputs and settings before execution. An approved continuous visual bridge can connect different scenes; unrelated resets start independent bases. Segment lengths follow action and handoff needs, not a mandatory 30-second scene rule.

## Character-image voice generation

Version 2.6.2 requires the G2-approved character-image node to be physically connected to, and consumed by, that role's audition and subsequent dubbing generation nodes. Read back the image handle/revision, connection and execution input before every run, including repairs. Final dialogue also uses the G4-approved voice so the image does not trigger a new voice on each line.

Existing G3/G4 voice Question content remains unchanged. An image in a card, a text description, or an image connected only to video is insufficient. Image-less narrators keep their existing exception. If the native audio operation cannot consume an image, hold the affected job and report that capability gap. These are workflow requirements; actual Lumina image-conditioned audio has not been run in this update.

## Approved audition to final dialogue

After G4 approval, physically connect the approved audition VO node to each corresponding final dialogue DL node and consume its audio through the real voice-reference input. Retain the approved CH → DL image connection too. A voice ID or written mention alone cannot replace the audition edge.

Use only `参考这个音色，生成“<exact screenplay dialogue for this role>”` as the DL prompt, substituting the verbatim line. Add no timbre, age, gender, pace, emotion or other explanatory voice prose. Store role/line IDs and provenance outside the prompt. Verify the approved audition revision, both actual input bindings and exact text before every run or retry.

Audition prompts, G3/G4 Question content and five-section video prompts remain unchanged. Downstream video inputs still use validated VR excerpts and/or DL assets, not all full auditions. This update was statically validated, not tested with actual Lumina generation.

## Generation prompt structure

The [room workflow](skills/creative-ad-director/references/room-generation-flow.md) and [prompt compiler](skills/creative-ad-director/references/shot-prompt-compiler.md) use **Task → Continuation starting state → Overall style → Timeline and picture → Unified requirements**. Each local interval combines action, camera, reaction, sound, text and outgoing state. The room’s effects-only audio and English text are examples, not global defaults. Inspection verified saved text/controls, not rendered-file metadata or a new end-to-end generation.

## Reference pacing

The [rhythm guide](skills/creative-ad-director/references/reference-rhythm.md) records visual observations from the supplied 51.1-second reference, approximate section timecodes and evidence limits. A Rhythm Map carries trigger/action/result beats, short inserts, reaction holds, heading cues and a calmer ending through script, shot prompts and the final edit. Longer generation units do not force longer editorial shots. Duration and ratio remain project choices.

Audio presence was verified in metadata; music, speech, BPM and sound synchronization were not perceptually verified. Proposed sound design stays distinct from observed markers. No source video or extracted frames are published. Static validation does not establish that a generated Lumina film matches the reference.

## Production sequence

1. **Four distinct concepts → native selection → complete screenplay → native script review.** Keep the user's intent and product facts while varying the story. Skip concept selection only when the user explicitly asks to directly execute an existing definite script. Derive duration from natural dialogue, action and story rhythm, honoring explicit duration constraints.
2. **Character/prop generation → native visual review.** Every visible character gets a landscape **16:9 front/side/back turnaround**, independent of final-video ratio.
3. **Native voice preference per speaking role → real audition.** Offer concrete voice choices, then generate approximately **20 seconds** of clean speech for each character/narrator.
4. **Native audition review → exact final dialogue.** Lock approved voices, synthesize the actual screenplay lines, and measure durations.
5. **Shot Production Master Table → native table review.** Include source-row coverage, boards, measured speech, timing, actions, camera, dialogue, actual input mappings, dependencies, job states, QC and approvals.
6. **Automatic shot generation and repair → native shot review.** Use each shot's actual character references and approved voice-derived audio. Wait for real predecessor video in same-scene continuations; reset the video dependency at scene changes.
7. **Native finishing choice → real Video Editor work → native final review.** Assemble approved clips, preserve voices/effects, and apply chosen captions with no background music.
8. **Confirm/export → verified playable, downloadable film.** Deliver the actual output and editable project when available.

All choices and revision details use the host's real Question interface, including native custom fields where supported. Replaying existing media does not regenerate it. Each approval is bound to exact visible/playable revisions. User-answer waits remain necessary; there are no approval-by-timeout shortcuts.

## Prevent the reported r2v audio errors

Observed errors for `dreamina-seedance-2-5` in r2v require **each attached audio ≥1.8s** and **combined attached audio ≤30.2s per request**. Prepare with a practical **2.0s minimum / 30.0s total margin**, and verify actual prepared-file durations.

A 20-second audition is for user review; it is not automatically the video input. Two full auditions would total 40 seconds. Derive short clean spoken reference excerpts from approved voices, bind only the current unit's required roles, and count **all** outgoing audio entries, including final dialogue when attached. Do not deduplicate only the accounting while leaving duplicate files in the payload.

The Agent performs the checks from native media metadata using the imported Markdown rules; no Python runtime or user-run command is required. The repository keeps `scripts/validate_r2v_audio.py` for developer-side regression checks only; it is excluded from the import ZIP. See [audio preflight](skills/creative-ad-director/references/r2v-audio.md). Invalid-parameter requests must be corrected before retry, never replayed unchanged.

## Scope and runtime requirements

Use for product launches/performance ads, TikTok/Douyin narrative ads, and social marketing creative. Preserve verified product states: still images do not establish opening, dispensing, paste/cream, exact materials/colors, or efficacy. White models help with geometry only.

Required model/resolution: Seedance 2.5 / native 720p, including rerolls and repairs. Ratio defaults to 16:9; an explicit ratio request may change only the ratio. No legacy model or resolution fallback. Missing required capabilities block the affected generation. Character-sheet image settings remain independent.

Full execution requires actual Canvas/Question tools, image/audio/video generation, duration measurement, polling/resume, inspection, Video Editor and export capabilities. A host in Manual mode may require switching to its supported automatic execution mode. The Skill cannot override the host setting, create missing tools, or supply an absent answer callback. Missing capability is a concrete blocker, not a reason to fake native cards or claim completed video.

## Install

Download [creative-ad-director-v2.6.2.zip](dist/creative-ad-director-v2.6.2.zip) and replace the previous imported Skill. Import `SKILL.md`, `agents/`, and `references/`. The ZIP contains only supported `.md` and `.yaml` files; all Python scripts and tests stay in the repository. Do not upload the repository source folder as the Skill package. The builder validates supported extensions (`.md`, `.txt`, `.json`, `.yaml`, `.yml`), lowercase extensions, and ASCII names of at most 64 characters before writing the ZIP.

## Instructions for use (under 1,000 characters)

Turn your idea into a video with Creative Ad Director.

1. Share your idea, product image/URL, references and constraints.
2. Choose from four distinct concepts through native Question options, then review the complete script. Skip concepts only when explicitly requesting execution of an existing script.
3. Approve 16:9 character sheets, choose voices and review ~20-second auditions.
4. Approve the segment/chain production table. Generate a base, inspect its ending, compile the successor’s five-section prompt, verify its real bindings, then extend. Keep independent scenes separate.
5. Review clips and the final edit through native options, then confirm export.

Videos default to 16:9, 720p, with audible scripted dialogue and no background music, including in post-production. Duration follows story rhythm. The agent advances after each approval, checks actual audio limits and preserves product evidence. Real native tools and supported continuation are required.

## Validate and build

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py skills/creative-ad-director
python3 skills/creative-ad-director/scripts/preflight.py
python3 -m unittest discover -s tests -v
python3 skills/creative-ad-director/scripts/build_skill.py \
  --output dist/creative-ad-director-v2.6.2.zip
```

The regression tests cover both reported duration failures, inclusive limits, combined voice/dialogue inputs, duplicate attachments, missing speakers, invalid/unverified durations, and source approval. Static validation is not an end-to-end Lumina run; native cards, actual conditioning, paid video jobs, resume behavior and exports still require live verification.
