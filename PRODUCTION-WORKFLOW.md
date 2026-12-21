# IN THIS WORLD — Production Workflow

## Project overview
**Project:** IN THIS WORLD  
**Format:** Roblox-style cinematic 3D animation  
**Episode 1:** The Glitch  
**Target duration:** 60 seconds  
**Structure:** Six scenes of approximately 10 seconds each

This document describes the repeatable workflow for producing episodes. The video files are stored separately and are not required in the GitHub repository.

## 1. Pre-production
1. Confirm the episode script and storyboard.
2. Check the character bible and approved character reference images.
3. Break the episode into scenes and shots.
4. Write a generation prompt for each shot, including setting, action, camera movement, lighting and mood.
5. Record any dialogue, sound effects and music needed.

## 2. Character and visual consistency
- Use the approved reference image for each character whenever the generation tool supports image references.
- Keep faces, hairstyles, outfits, colours, proportions and signature accessories consistent.
- Keep Shadow's face hidden and his eyes electric blue.
- Review every generated image or clip before using it.
- Regenerate or correct clips that noticeably change a character's approved appearance.
- Do not assume a text prompt alone will preserve identity perfectly.

## 3. Scene generation
For each scene:
1. Generate or prepare a clear starting image / keyframe.
2. Check the composition, character identities, clothing and environment.
3. Animate the approved image or generate the video clip using the chosen video tool.
4. Keep each clip close to the storyboard's planned duration.
5. Save the original output with a clear scene number and version.
6. Record the tool, model, settings and prompt used.

Suggested file naming:
- `S01-The-Perfect-City-v01`
- `S02-The-Object-Falls-v01`
- `S03-The-World-Glitches-v01`
- `S04-The-Hidden-Truth-v01`
- `S05-The-Watcher-v01`
- `S06-No-Turning-Back-v01`

## 4. Editing and sound
1. Arrange the six approved clips in storyboard order.
2. Trim transitions so the complete episode is approximately 60 seconds.
3. Add dialogue, ambience, sound effects and music.
4. Balance audio so dialogue remains clear.
5. Add titles or captions where needed.
6. Watch the full edit and check continuity, pacing and audio before export.

## 5. Quality-control checklist
- [ ] All six scenes are present and in the correct order.
- [ ] The episode is close to 60 seconds.
- [ ] Character designs match the approved references.
- [ ] No unintended face, outfit or accessory changes appear.
- [ ] Dialogue and sound are clear and correctly timed.
- [ ] Transitions and camera movement feel consistent.
- [ ] The final export plays correctly on a phone and computer.

## 6. File organisation
Keep production media outside GitHub if files are large. The GitHub repository is the project's documentation and portfolio, not the required storage location for the finished video.

Suggested local/cloud folder structure:

```text
IN-THIS-WORLD/
├── 01-Planning/
│   ├── Script/
│   ├── Storyboard/
│   └── Character-Bible/
├── 02-Character-References/
│   ├── Alex/
│   ├── Mia/
│   ├── Jayden/
│   ├── Zara/
│   └── Shadow/
├── 03-Generated-Clips/
│   ├── Scene-01/
│   ├── Scene-02/
│   ├── Scene-03/
│   ├── Scene-04/
│   ├── Scene-05/
│   └── Scene-06/
├── 04-Audio/
├── 05-Editing-Project/
└── 06-Final-Exports/
```

## 7. Production log
For each generated shot, record:
- Scene and shot number
- Prompt and reference images used
- Tool and model
- Generation settings and credits used
- Output filename
- Review status and any corrections

## 8. GitHub contents
The repository should contain project documentation such as:
- `README.md`
- `IN-THIS-WORLD-SCRIPT.md`
- `IN-THIS-WORLD-STORYBOARD.md`
- `CHARACTER-BIBLE.md`
- `PRODUCTION-WORKFLOW.md`

Character reference images may also be added if desired and if their file sizes are suitable. The finished video does not need to be uploaded.

## Current production status
- [x] Project concept and visual direction established
- [x] Episode 1 script prepared
- [x] Episode 1 storyboard prepared
- [x] Character designs documented
- [x] Production workflow documented
- [ ] Generate and review the six scenes
- [ ] Edit and export Episode 1
