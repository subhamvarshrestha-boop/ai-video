# Repository Guidelines

## Workspace layout
This directory groups related projects and is not itself a Git repository. `shorts-studio/` is the active Remotion app: compositions live under `src/videos/<name>/`, and each new composition is registered in `src/Root.tsx`. Per-short scripts, voice, audio, and timing data live under `shorts/<name>/`; helpers are in `scripts/`, and renders and QA output go under `out/`. `toon-body-short/` and `claude-animated-shorts/` hold workflow docs, rules, examples, and reusable templates. For toon-body work, treat `shorts-studio/` as the living source: sibling templates are snapshots and may lag. Read the relevant `SKILL.md` and `RULES.md` before workflow changes.

## Development and validation
Run app commands from `shorts-studio/`. Use `npm run studio` to preview and `npm run typecheck` for TypeScript checking. Render scripts include `npm run render:bridge`, `npm run render:trailer`, and `npm run render:ep01`. For a targeted visual check, run `COMP=<composition> node scripts/bridge-stills.mjs out/<name>/x_ 100,400 0.5`, using the composition ID from `Root.tsx`. For a finished video, run `.venv/bin/python scripts/short_qa.py <video.mp4> <outdir> [shots.json]`; the third argument is optional. The package defines no unit-test or lint script; use typecheck, rendered stills, and video QA as appropriate.

## Code conventions
Follow the existing TypeScript style: two-space indentation, double quotes, semicolons, and strict typing. Keep animation deterministic and derive frame changes from Remotion’s `useCurrentFrame()`; avoid wall clocks and unseeded randomness. Keep shot timing and staging in each video’s existing files, and reuse helpers in that video’s folder. Preserve pinned rendering dependencies unless a change is verified with a render.

## Changes and review
No root-level commit history, PR template, or contribution policy is present. The only Git history is in the nested skill repository. For a change proposal, identify the project folder, summarize the behavior changed, list checks actually run, and attach a representative still sheet for visual work.
