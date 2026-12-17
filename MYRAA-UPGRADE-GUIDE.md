# MYRAA upgrade guide

**Start here:** Keep MYRAA as the Windows desktop app. Add one small, reviewable coding workflow from ALTREX first. Do not merge all three folders or replace voice, the 3D character, or existing settings.

## Proposed features at a glance

| Priority | Feature | What you’ll be able to do |
|---|---|---|
| Keep | MYRAA’s existing companion | Keep the 3D character, voice and permission-based screen sharing. |
| 1 | Coding workspace inspired by ALTREX | Give a task in Bengali or English. Review the proposed file changes and have MYRAA test them in a copy, without touching your original project. |
| 2 | Test report and one-click undo | See which checks passed, failed or didn’t run. Restore the checkpoint if you don’t want the change. |
| 3 | Local-first model switching | Use Ollama for text when available. If it’s unavailable, use only an API you’ve approved. See which provider and model answered. Private files are never sent as a silent fallback. |
| Design track | Switchable interface modes | Keep MYRAA Classic as the default and let the admin switch to ZORION Style without changing personas, conversation or permissions. The exact visual match requires a verified ZORION screen or editable UI source. |

**Status:** These are proposed additions, not features already built or tested.

## Full requirements: 19 capabilities

This is the MYRAA product scope. Keep MYRAA as the base application, use ZORION as the visual reference, and use ALTREX as a reference for coding and verification. The acceptance checks below are targets, not claims that the features are already built or verified.

| # | Capability | How it should work | Acceptance check |
|---|---|---|---|
| 1 | Chat | The admin can type in Bengali or English, switch personas and reopen earlier conversations. | A real model answers both languages; a restart preserves the right conversation. |
| 2 | Voice communication | The admin can talk and hear a reply, interrupt playback, or switch back to text. | Verify with a real microphone and speakers; Stop closes the active audio session. |
| 3 | Research and development | Research topics, GitHub projects and markets; return dated sources, comparisons and a suggested next step. | Source links open and support the claims; opinions are marked separately from evidence. |
| 4 | Coding | Plan a change, work in a project copy, show the diff, run known project checks and offer undo. | Original files stay unchanged; failed checks are shown honestly; rollback restores the checkpoint. |
| 5 | Create skills | Turn a repeated workflow into a reusable, versioned skill with inputs, allowed tools and expected outputs. | A sample task passes in isolation; the skill remains inactive until approved. |
| 6 | Update skills | Propose a new version, show what changed and test it against the old workflow. | Existing examples still work, and the previous version can be restored. |
| 7 | Create and use agents | Create a specialist for a bounded job, such as research, and pass it only the files and tools it needs. | A worker returns its result to the assigned task and stops when the job or time limit ends. |
| 8 | Update agents | Version each agent’s instructions, tools and limits. Keep permission changes separate from ordinary edits. | The admin can review the change and revoke access; queued tasks cannot start with revoked permissions. |
| 9 | Male and Female modes | Give each persona distinct voice and conversation styles, with selectable expressive tones such as warm, calm or energetic. These simulate expression, not real emotions. | Switching persona changes voice/style without mixing private history. |
| 10 | One admin communication hub | Use one admin inbox with named recipients. Separate histories by default, with an admin-controlled shared mode. | Admin can see the timeline; neither persona receives the other’s private context unless sharing is enabled for it. |
| 11 | Update one another | Let the personas send a task summary or request a second opinion in an approved shared space. Show who sent what; limit the exchange so it cannot loop. | A shared handoff reaches the intended persona; private memories and secrets are not included. |
| 12 | Camera and microphone | Let the admin select a device, preview the camera and allow or revoke each input independently. | Denied access does not start capture; indicators show active devices; Stop turns them off. |
| 13 | Screen share and screenshots | Share one chosen window or take a screenshot on demand. Show which window is shared and provide preview before sending. | Unshared windows are not captured; stopping the session ends capture. |
| 14 | See, hear, analyze and guide | Explain what is visible or audible in the authorized input and guide the admin step by step. Viewing, recording and computer control remain separate permissions. | MYRAA can guide a real demo task without clicking or typing unless that action is separately allowed. |
| 15 | Script-to-video and image generation | Turn a script into a storyboard, narration, background music and video; provide a separate image generator. Keep scenes editable and preview assets before export. | A test script exports a playable video with synchronized voice and music; an image exports separately. Use licensed or approved assets. |
| 16 | API fallback when the server is unavailable | Detect when the local model is unavailable and offer an approved API route. Show which provider answered; keep sensitive inputs local unless explicitly allowed. | Simulate an outage with fallback off and on; verify no silent upload. |
| 17 | Multiple API providers | Support multiple configured providers through the existing model layer. Store keys securely and set per-provider capabilities, timeouts and spending limits. | Switch between two configured providers without exposing keys; failures and quota limits are clear. |
| 18 | Adapt GitHub links into skills | Inspect the repository, identify the useful capability, check reuse rights and dependencies, and propose a tested skill or adapter. A link alone is not permission to run its code. | A sample link produces a report and a candidate skill; nothing installs or executes automatically. |
| 19 | Controlled self-update | MYRAA can identify a missing capability and propose an update. Test the new version separately, show the changes and ask the admin before activation. Keep a restore point and audit history. | Rejecting the update leaves the current app intact; accepting and later rolling back preserves settings and data. |

### Build and verify in this order

1. **Private baseline and UI shell:** verify existing chat, voice and character on Windows. Prototype the ZORION-inspired main window and compare it against source or screenshots before switching the default.
2. **Conversation and personas:** complete Bengali and English chat and voice, persona selection, the single admin inbox and the shared/private toggle. Verify who can see what.
3. **Research and coding:** add sourced research and the ALTREX-style project-copy workflow. Verify a clean diff, real test output and restore on a disposable project.
4. **Device guidance:** add independently scoped camera, mic, screen and screenshot controls. Test permission denial and stopping each live input.
5. **Routing and reusable work:** test local-to-approved-API fallback and two provider connections. Then add versioned skills, GitHub adaptation and bounded specialist agents. Use test data and keep new capabilities inactive until reviewed.
6. **Media and updates:** finish image and video jobs with previews. Verify the reviewed-update process and rollback before enabling it on the main installation.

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

### Interface mode switch

Add **Settings → Appearance → Interface mode**, with **MYRAA Classic** and **ZORION Style**. Classic is the default on first launch; ZORION Style is optional. Apply the layout change without restarting and save the admin’s selection for the next launch. If ZORION Style fails to load, fall back to Classic without changing chat history or settings.

**Interface mode and persona mood are separate.** Either layout works with the Male or Female persona and any expressive tone. Switching layouts must not change the selected persona, voice, mood, provider, chat draft or active task. Keep the microphone and screen-sharing state visible; switching modes must never start capture, hide Stop or grant a device permission. Mood alone does not switch the layout automatically.

**Pass criteria:** Switch back and forth during a chat with an unsent draft, an active voice session and an open coding task. Verify the same state survives, controls remain usable, and the selected layout persists after restart. Check simulated layout failure returns to Classic. Show the ZORION option in the normal settings only after those checks pass.

### What the user sees

| Area | Proposed layout and behavior | Connect it to |
|---|---|---|
| Main window | Keep the character visible beside the conversation on a wide window. On a narrow window, make the conversation full width and let the character collapse without stopping the session. | Existing MYRAA character and chat, not a second renderer or chat engine. |
| Chat composer | One place to type in Bengali or English, attach a file or start the microphone. Show clear listening, thinking, replying and disconnected states. Keep Stop reachable whenever the mic or screen is active. | Existing chat and permission controls. |
| Coding workspace | Select a project copy, give a task, and see the plan and proposed changes. After approval, run the project’s checks and show results with a restore option. | The ALTREX-inspired workflow in Step 2. Hide or label the controls until they actually work. |
| Settings and status | Keep provider/model selection, character settings and device permissions easy to find. Clearly show what model answered and whether the microphone or screen is active. | Existing MYRAA settings and model selection; add fallback status only when Step 3 is built. |

### How to implement it

1. **Inventory ZORION’s screens.** Record navigation, panel sizes, fonts, colors, spacing and window behavior from verified source or screenshots. Note which pieces are styling, which are real controls, and which aren’t needed in MYRAA. Avoid guessing from icons.
2. **Prototype the layout.** Start with the main window and chat on the private branch. Use `src/App.tsx` and `src/index.css` as review starting points. Keep MYRAA Classic permanently available; do not replace it when ZORION Style passes testing.
3. **Connect real features one at a time.** Reuse MYRAA’s existing settings, model selector and character components. Wire chat first, then voice and screen controls, then the coding view. Keep unfinished sections out of the default interface rather than showing dead buttons.
4. **Verify before switching the default.** Compare against the ZORION reference at compact and wide Windows sizes. Check keyboard navigation, focus and readable text at 100% and 125% display scaling. Test real chat, the character, start/stop microphone and start/stop screen sharing. Confirm no loss of existing settings or conversations, and verify users can switch back to MYRAA Classic at any time.

**First UI milestone:** a ZORION-inspired main window with MYRAA’s real chat and character working. The coding panel and model status follow when those features are verified.

## 5. Extend in small releases

1. **Voice, camera and screen:** Keep live voice and the character. Separate permissions to look, listen, record and control. Verify that Stop ends the active stream. Test Bengali on real hardware.
2. **Research and scripts:** Start with read-only research with links and clear source dates. Turn repeated work into saved, versioned scripts with specific inputs, allowed tools and approval points.
3. **Skills and agents:** Let MYRAA propose or update a skill from a GitHub reference. Verify licence and dependencies, test with sample data in isolation, then have the admin approve activation. Give workers bounded access and a stop control. Use the same review and rollback process for app updates.
4. **Personas and media:** Keep Male and Female profiles in one admin-controlled inbox, with shared history off by default. Add script-to-video, narration, music and image generation as separate jobs with previews. Treat ordinary calls as a separate integration; confirm recipient and purpose before dialing and don’t record by default.

Before copying any source or assets, verify reuse rights and preserve licence notices. Do not treat a private repository or a bundled dependency licence as permission to reuse application code.

**First release target:** one Bengali or English coding request, one test project, one reviewed change, one verified download, and a working rollback. Everything else follows after that works.
