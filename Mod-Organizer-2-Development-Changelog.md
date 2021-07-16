_See [Mod Organizer 2 Changelog](https://github.com/Modorganizer2/modorganizer/wiki/Mod-Organizer-2-Changelog) for changes to released software._

<br> _Older: [2.4.0](https://github.com/ModOrganizer2/modorganizer/wiki/Mod-Organizer-2-Development-Changelog-2.4.0), [2.3.0](https://github.com/ModOrganizer2/modorganizer/wiki/Mod-Organizer-2-Development-Changelog-2.3.0), [2.2.2](https://github.com/ModOrganizer2/modorganizer/wiki/Mod-Organizer-2-Development-Changelog-2.2.2), [2.2.1 and before](https://github.com/ModOrganizer2/modorganizer/wiki/Mod-Organizer-2-Development-Changelog-older)._

## 2.4.3 alpha1
Improvements:
  - Fix download status ordering not ordering by newest files first.
  - Support Nexus file archiving change that caused a couple of bugs with the update check and download query.
  - Added FaceGenData modlist filter and content icon.

Plugin interface:
  - Plugins can now access the virtual file tree using `virtualFileTree()`
  - Removed boost as a dependency in `uibase`