# Working on Coachmark

Coachmark is a Mac menu bar app that notices how a student works and suggests AI tools and workflows that would help them. It's written in Swift with SwiftUI and runs on macOS 14 or later.

Four of us are building it together for a class, and most of us aren't developers. So if you're a coding agent helping someone here, please explain what you're doing in plain words, and check with them before you do anything big.

Each person builds their own features. Our team plan says who builds what, which files each feature touches, and how we'll know each feature is done. The person you're helping should paste their section of the plan in at the start. If they haven't, ask them for it before you write any code.

## Building and testing

- Build the app with `./scripts/build-app.sh`. It puts the app at `~/Library/Developer/Background AI Coach/Coachmark.app`.
- Run the self-test after every change. It checks the app's logic without opening any windows:

  ```bash
  RECOMMENDER_DATA_DIR=/tmp/coachmark-selftest ~/Library/Developer/"Background AI Coach"/Coachmark.app/Contents/MacOS/Recommender --selftest
  ```

  The self-test changes the app's demo settings while it runs. So always point `RECOMMENDER_DATA_DIR` at a scratch folder like this one, and never at the app's real data folder.
- `./scripts/run-personas.sh` opens a demo with made-up students. It doesn't need any permissions, so it's the easiest way to see a change for yourself.
- Unless the build is signed with an Apple Development certificate, macOS asks for its permissions again after every rebuild. That's expected. Test in the persona demo or the self-test when you can.

## Where things are

- All the Swift code is in `Sources/Recommender/`.
- `Resources/catalog.json` is the list of tools and workflows the app can suggest.
- `web/` is the demo website, and `scripts/` has the scripts that build and run the app.
- The student's settings live in `Preferences`, in `Store.swift`. The app's log of what happened, like a card being shown or a student finishing a setup, is `OutcomeLog` in the same file.
- `SelfTest.swift` holds the self-test checks.

## Git and pull requests

The teaching team will look at the commit history to see who built what, so it matters that each person's commits stay their own.

1. Work on a branch named after the person and their feature, like `helen/pause-point-timing`, made from the latest `main`. If `main` moves on while you work, merge it into the branch. Don't rebase a branch that's already been pushed.
2. Never commit to `main`, never force-push, and never merge a pull request. Felix reviews every pull request and merges it.
3. Commit in small steps, one change per commit. Write each message as a plain sentence that says what the commit does, like the ones already in the history ("Rename the app to Coachmark and add an app icon").
4. Commit with the person's own git name and the email on their GitHub account. Check `git config user.name` and `git config user.email` before the first commit. If either one is missing, ask the person. Don't make them up.
5. Before every push, run the build and the self-test, and fix anything your changes broke. If a check fails that has nothing to do with the person's feature, tell them instead of fixing it, since it probably fails on `main` too. For example, the screen timing check can fail on a slower Mac.
6. Open a draft pull request into `main` as soon as the first commit is pushed, with `gh pr create --draft --base main`. In it, say what the feature does and how to test it. When the feature passes its "done" check from the plan, mark it ready with `gh pr ready`. If `gh` isn't set up, help the person open the pull request on github.com instead.
7. When Felix leaves review comments, fix them with new commits on the same branch.

## Staying in your lane

- Only change the files listed for the person's feature. If you need to change any other file, stop and ask first, since someone else may be working in it.
- Don't reformat, rename or move code you aren't changing. It makes everyone else's merges harder.
- Don't add new packages to `Package.swift` without asking.
- Everyone adds settings to `Preferences` in `Store.swift`, so that's the one file we all touch. Add new fields at the end of the struct. Then add a matching line at the end of `init(from:)` that falls back to the default with `decodeIfPresent`, the same way the existing fields do. That way settings people saved with an older version still load.
- Record events by appending an `OutcomeEvent` to `OutcomeLog`, the same way `AppModel.swift` already does. The app already records `shown`, `setup_started`, `setup_done`, `later`, `dismissed` and `reused`. We've agreed on these new names, so use them exactly as written:
  - Pause-Point Timing: `held_for_pause`, `shown_at_pause`, `shown_immediate`
  - The "Did I read this right?" check and the workflow fit check-in: `read_confirmed`, `read_corrected`, `fit_checkin`
  - Paced Introductions and Workflow Shortcuts: `intro_held`, `shortcut_used`

  If a feature needs an event that isn't on this list, ask before adding it, because the weekly school report counts these events.
- Add a check for the feature to `SelfTest.swift`.

## Privacy

Coachmark's promise to students is that what it sees stays on their Mac.

- Don't add any network calls to the app.
- Never save window text, screen contents or screenshots to disk. The app only keeps short labels of what it noticed, and it deletes them after 14 days.
- Anything the app reads from the screen stays on the Mac. Never send it to a cloud AI model or to any server.
