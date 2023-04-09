**New features:**
- Added progress to patching and backup
- Starting a game download now automatically changes the selected app to that game
- When installing a cosmetic if there are 2 cosmetic types with the same extension it'll install the cosmetic for the type that is selected in the ui
- Added patching status of currently selected game to log uploads
- Added some logging to backup and restore so those actions show up in upload logs.
- Added splash screen to QAVS to show that it's loading
- OculusDB will now always auto select only quest when searching for games
- The mods site will now show a warning when you have a version installed which doesn't support mods
- Added `get mods` button to installed mods tab which opens the get mods tab. This should make it more obvious where to get mods for certain users

**Bugfixes:**
- Fixed game download progress not updating correctly in ui
- Fixed password being sent in clear text by requesting download progress from the QAVS api
- Fixed obb downloads (they now get requested from Oculus instead of OculusDB thus always downloading the correct files, they also get put in the correct folder now making you actually able to restore them)
- Fixed some typos
- Updated some texts to be clearer
- Fixed some bugs related to directory creation on downgrading which should make Blade & Sorcery work along some other games with special characters in their name

**Under the hood changes:**
- Revamped complete api (api responses, api paths, correct http requests)
- Revamped format of cosmetics.json
- Changed from cosmetics file types to cosmetic ids (name + filetypes)
- Removed some unused routes(`/google`, `/android/installapk`, `/isonlyappdata` => `/api/backupinfo` will now be used instead)