# MYRAA upgrade guide

**Start here:** Keep MYRAA as the Windows desktop app. Add one small, reviewable coding workflow from ALTREX first. Do not merge all three folders or replace voice, the 3D character, or existing settings.

## Proposed features at a glance

| Priority | Feature | What you’ll be able to do |
|---|---|---|
| Keep | MYRAA’s existing companion | Keep the 3D character, voice and permission-based screen sharing. |
| 1 | Coding workspace inspired by ALTREX | Give a task in Bengali or English. Review the proposed file changes and have MYRAA test them in a copy, without touching your original project. |
| 2 | Test report and one-click undo | See which checks passed, failed or didn’t run. Restore the checkpoint if you don’t want the change. |
| 3 | Local-first model switching | Use Ollama for text when available. If it’s unavailable, use only an API you’ve approved. See which provider and model answered. Private files are never sent as a silent fallback. |
| Design track | ZORION-inspired interface | Give MYRAA a ZORION-style layout while keeping MYRAA’s own character, chat, voice, settings and permissions. The exact visual match requires a verified ZORION screen or editable UI source. |

**Status:** These are proposed additions, not features already built or tested.

## What is in the private repository

| Folder | What I verified in GitHub | Role |
|---|---|---|
| `MYRAA-source-1.5.2` | Editable Electron/React and Python desktop-agent source; existing model adapters, API hub and test scripts. Its README describes Gemini Live voice, a 3D companion and permission-based screen use. | Base application. Extend existing interfaces. |
| `ALTREX CODE SOURCE CODE` | Editable Electron/TypeScript code, including provider and verification tests. The README describes provider routing, checkpoints, review and project test execution. | Reference for safe project editing, verification and provider routing. |
| `ZORION NEW UPDATE_` | The current `main` tree shows Windows runtime files under `ZORION/_internal`. I did not find editable ZORION application modules or a source build entry point there. `base_library.zip` alone does not establish that it contains ZORION application source. | Identify the source path or original source archive before deciding which features to reuse. |

This is a source review and implementation plan. No executable, live model, or integration test was run.

## 1. Establish a working baseline

1. Make a private working branch, for example `myraa-upgrade`. Leave the three imported folders intact and keep credentials and personal data out of Git.
2. On a Windows test machine, follow the MYRAA README to set up Node and the Python desktop-agent dependencies. Review dependency installation and scripts before running them. Use a test character you have permission to use.
3. From the MYRAA folder run `npm test`, `npm run test:api-hub`, `npm run test:screen-vision` and `npm run build`. These commands are defined in its `package.json`. Record what actually passed; separate automated checks from real microphone, display and model tests.
4. Open MYRAA with a test profile. Check chat, voice start/stop, screen permission and the 3D character before changing anything. A missing API key or device should be marked untested, not passed.

## 2. Build the first upgrade: a coding task you can review

- **Input:** Choose a disposable project copy and give MYRAA one small task, such as “Add a Download button to the demo page.” Use a fixture with no real credentials or customer files.
- **Plan and preview:** Adapt ALTREX’s checkpoint/diff/verification workflow rather than copying its entire app. Give MYRAA access only to the selected copy. Show the planned change and limit edits to that workspace.
- **Apply and test:** Review the proposed diff. Run only the known project checks in the test copy, then show the files changed, checks run, pass/fail results and a restore option. No push or deployment from the assistant.
- **Pass criteria:** The download works, an unrelated file is unchanged, a failed test is reported as failed, cancel leaves the original intact, and restore recovers the exact checkpoint. The existing MYRAA voice, chat and character still work. Start with this single flow before adding wider tool access.

## 3. Add reliable model fallback without mixing chat and voice

Reuse the existing MYRAA model adapters and API hub. Compare ALTREX’s provider service and consent tests before adding overlapping code. Introduce one local text route first, then one explicitly approved API fallback. Display the provider and model that answered. If local inference is unavailable, never silently send private text, code or screenshots to an external provider. Keep keys in the OS credential store or existing encrypted settings, not logs or source. Add timeouts and a spending cap. Test local success, local unavailable with cloud off, one approved fallback and a rejected cloud request. Keep Gemini Live voice on its existing path until a replacement is tested separately with real audio.

## 4. Add the ZORION interface to MYRAA

### What changes, and what stays the same

Use **ZORION as the visual reference, MYRAA as the working app, and ALTREX as the reference for the coding workflow**. Recreate the relevant ZORION layout and interaction patterns in MYRAA’s existing React interface. Do not replace its Electron shell, 3D character renderer, voice pipeline, chat history, model settings or desktop permissions. This is a UI integration, not a merge with the ZORION runtime.

**What is confirmed:** In the GitHub tree reviewed, I found ZORION icons and bundled runtime files, but no editable ZORION UI or screen reference that establishes its layout, colors and behavior. The screen map below is a **proposed MYRAA layout**, not a description of the ZORION design. Use your editable UI source or screenshots of ZORION’s home screen, chat and settings to match it accurately. Check reuse rights before copying any assets, fonts or code.

### What the user sees

| Area | Proposed layout and behavior | Connect it to |
|---|---|---|
| Main window | Keep the character visible beside the conversation on a wide window. On a narrow window, make the conversation full width and let the character collapse without stopping the session. | Existing MYRAA character and chat, not a second renderer or chat engine. |
| Chat composer | One place to type in Bengali or English, attach a file or start the microphone. Show clear listening, thinking, replying and disconnected states. Keep Stop reachable whenever the mic or screen is active. | Existing chat and permission controls. |
| Coding workspace | Select a project copy, give a task, and see the plan and proposed changes. After approval, run the project’s checks and show results with a restore option. | The ALTREX-inspired workflow in Step 2. Hide or label the controls until they actually work. |
| Settings and status | Keep provider/model selection, character settings and device permissions easy to find. Clearly show what model answered and whether the microphone or screen is active. | Existing MYRAA settings and model selection; add fallback status only when Step 3 is built. |

### How to implement it

1. **Inventory ZORION’s screens.** Record navigation, panel sizes, fonts, colors, spacing and window behavior from verified source or screenshots. Note which pieces are styling, which are real controls, and which aren’t needed in MYRAA. Avoid guessing from icons.
2. **Prototype the layout.** Start with the main window and chat on the private branch. Use `src/App.tsx` and `src/index.css` as review starting points. Keep the existing view available until the new layout passes testing.
3. **Connect real features one at a time.** Reuse MYRAA’s existing settings, model selector and character components. Wire chat first, then voice and screen controls, then the coding view. Keep unfinished sections out of the default interface rather than showing dead buttons.
4. **Verify before switching the default.** Compare against the ZORION reference at compact and wide Windows sizes. Check keyboard navigation, focus and readable text at 100% and 125% display scaling. Test real chat, the character, start/stop microphone and start/stop screen sharing. Confirm no loss of existing settings or conversations, and verify the old layout can still be restored.

**First UI milestone:** a ZORION-inspired main window with MYRAA’s real chat and character working. The coding panel and model status follow when those features are verified.

## 5. Extend in small releases

1. **Voice, camera and screen:** Keep live voice and the character. Separate permissions to look, listen, record and control. Verify that Stop ends the active stream. Test Bengali on real hardware.
2. **Research and scripts:** Start with read-only research with links and clear source dates. Turn repeated work into saved, versioned scripts with specific inputs, allowed tools and approval points.
3. **Skills and agents:** Let MYRAA propose or update a skill from a GitHub reference. Verify licence and dependencies, test with sample data in isolation, then have the admin approve activation. Give workers bounded access and a stop control. Use the same review and rollback process for app updates.
4. **Personas and media:** Keep Male and Female profiles in one admin-controlled inbox, with shared history off by default. Add script-to-video, narration, music and image generation as separate jobs with previews. Treat ordinary calls as a separate integration; confirm recipient and purpose before dialing and don’t record by default.

Before copying any source or assets, verify reuse rights and preserve licence notices. Do not treat a private repository or a bundled dependency licence as permission to reuse application code.

**First release target:** one Bengali or English coding request, one test project, one reviewed change, one verified download, and a working rollback. Everything else follows after that works.
