## Things to keep an eye on (most likely untested by beta-testers)

- Tutorials

## Before the first Release Candidate

- Notify translators on Discord that they can start translating.
- Notify theme authors if they need to update their themes.
  - Also check the themes in the `modorganizer` repository.

## For the release

1. Create a draft release on Github:
   1. Update `version.rc` in `modorganizer` and `uibase`. Make sure `FILEFLAGS` is `(0)`, not `VS_FF_PRERELEASE`. Commit and push.
   2. Build the release (`mob -d somewhere release official master`).
   3. Create a **draft release** on Github. Get other devs to test it to make sure everything's fine.

2. After other devs have approved the release, update documentation:
   1. Github: Update the [What's New](https://github.com/ModOrganizer2/modorganizer/wiki/What%27s-New) and [Changelog](https://github.com/ModOrganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) wiki pages.
   2. Nexus: Update the News section in the main description.
   3. Nexus: Update the Logs tab (manage/documentation, add new changelog at the bottom).

3. Create the release on Nexus.
   1. Notify Pyckysaurus or other Nexus staff/moderators of intention of releasing to have them ready to approve the file.
   3. Upload the files, make sure to select the ones they're replacing (best if a Nexus Verified Mod Author does this step since the system trusts them more).
   4. They may be quarantined by Nexus because of AVs, wait for Picky or Nexus moderators to approve them (even if not notified they get to it sooner or later).
   5. Either use the "update version" checkbox when uploading a file or make sure to change the version (manage/mod details).

4. After Nexus has approved the files, publish the draft release on Github.

5. Socials:
   1. Make a reddit post in r/skyrimmods.
   2. Post a message in #dev-builds pinging @ everyone with a link to the reddit post.

6. Branch all repos.