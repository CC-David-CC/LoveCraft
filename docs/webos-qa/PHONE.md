# LoveCraft in WebOS

Open **Apps → Office → LoveCraft** as a guest or after signing in. The browser profile keeps the manuscript library in IndexedDB. Use **Chapters → Export backup…** to keep a separate editable `.prosecraft` copy or move a project to another browser.

## Phone check

Samsung Galaxy S10+, Android Chrome 158.0.8127.92, 411 CSS pixels wide. Start with a clean library and create a novel named **Harbor notebook**. Type “At dawn the lantern led us home.” in the first scene. Wait for **All changes saved**, refresh WebOS, open LoveCraft again, and return to **Chapters → Scene 1**. The same seven words should appear.

Choose **Chapters → Export backup…**. Confirm the suggested filename ends in `.prosecraft`. In a fresh browser profile, choose **Open backup…** and select the backup from Downloads. Verify the name, chapter and sentence, then return to the scene to keep writing.

| Workflow | Coverage |
| --- | --- |
| Create, write and reopen an everyday manuscript | Phone baseline |
| Export and restore an editable manuscript backup | Phone baseline |
| Outline, reorder chapters and manage scene labels | Outline summary saved and reopened. Reordering and labels remain in the desktop queue. |
| Plan a book in Storyboard and Network | Additional desktop check |
| Add research, citations and comments | Additional desktop check |
| Import and format a screenplay | Additional desktop check |
| Publish the manuscript in reading formats | Desktop plain text passed. Other publishing formats remain in the desktop queue. |
| Synchronize manuscripts across devices | Native folder sync and CraftCloud are separate from this browser profile |

The phone baseline covers two of the eight documented workflows. It includes the file cycle that preserves an editable manuscript. Use LoveCraft's file picker for backups. Direct My files handoff remains queued.

## Results

The physical phone passed writing with the keyboard open at a 432-CSS-pixel canvas height, plus reload, editable export, fresh guest restore, picker cancellation and launcher return on minimize. The screenshots are from optimized isolated viewer `a723b37c8e58`.

Linux Chromium 158.0.8127.36 at 820 and 1300 CSS pixels passed the edit, reload and backup cycle. At 1300 CSS pixels, Publish exported `harbor-notebook.txt` with the edited text. A changed outline summary reopened alongside the original scene.

The original `abef0567e680` source reproduced failures in picture wrapping and restoring a long-titled project from Trash. The correction passed the repository checks for formatting, Clippy, native tests, dependency layers and WebAssembly. The native suite recorded 608 passes and 7 existing ignored tests.

## Build

From the LoveCraft source root, run `cargo xtask ci`. With the repository-pinned Rust toolchain, Trunk, wasm-bindgen, Binaryen and font inputs in place, run `trunk build --release --locked --public-url ./` from `apps/prosecraft-rs-web`. WebOS packages that output through `scripts/package_lovecraft.mjs`.

## Galaxy S10+ screenshots

![Project creation with the Create button in view](project-starter.png)

![The scene while the software keyboard reduced the browser viewport](writing-before-keyboard-dismissal.png)

![The seven-word manuscript after refreshing WebOS](manuscript-reopened.png)

![The project restored from an editable backup](backup-restored.png)
