# Version history

Every version stays on the [Releases page](https://github.com/Backwatcher/backmarks-releases/releases). Newest first.

## 0.35.0 (December 30, 2026)

**New**
- Calendar, in the list on the left: every day of a year as a small square, colored by how many bookmarks you added, or how many pages you visited. Click a day or a month to see everything in it, as a list or in folders.
- Every bookmark and every visit in a list shows the time under its date, and lists are sorted by both. In History, click the Visited heading to turn the order around.
- When Backmarks opens, it tells you if a browser you imported has new bookmarks. Yes imports them, No closes the box. If you moved bookmarks to another folder in the browser, it asks whether to move them in Backmarks too. You can turn this off in Settings.
- Send to browsers shows what goes in before anything is sent: how many bookmarks and folders, and what's left out.
- You can send your dupes too. Each one goes in a folder called Duplicates, inside the folder of the bookmark it's a copy of.
- Send to browsers asks what to do with your locked folders: keep them in Backmarks, or send them as normal folders.
- New dupes remember the folder they were in. Right-click one to put it back there.
- Lock now asks how the folder should open: with Touch ID, or with a password you type.

**Fixed**
- Restoring the oldest of your backups works. Before, it could be removed just before it was needed.
- If the settings file gets damaged, Backmarks brings back the last good copy and tells you. One damaged backup no longer hides the others.
- Checking links can't get stuck on a page that never ends.
- With several Chrome profiles, importing one no longer brings back bookmarks you deleted from another.
- Search and sorting understand words in every alphabet.
- Spreadsheets show letters like é and ñ right in Excel.
- Reminders set for next month work on the last days of a month.

**Good to know**
- Includes 0.32.1 to 0.34.3, which weren't released.
- The first time it opens, Backmarks only takes note of where your bookmarks are. It can tell you about moved ones from the next time on.
- Safari: after this update, macOS may take away Backmarks' permission to read your Safari bookmarks. To give it back: open System Settings > Privacy & Security > Full Disk Access, turn Backmarks off, then on again. If macOS asks to Quit & Reopen, click Later. Backmarks carries on by itself.

## 0.32.0 (December 26, 2026)

**New**
- Clean links: takes tracking junk (like `?utm_source=...` and `fbclid`) out of your links, and finds the extra copies it was hiding. It's in Bookmark health. You see how many first, and you can Undo.
- Archive: for bookmarks you're done with but want to keep. Right-click a bookmark and choose Archive. It leaves your lists, search still finds it, and Put back from Archive returns it to its folder.
- Search inside saved pages: the search box now also looks at the words inside pages you saved offline, and shows the piece of text it found.
- Offline Copies: a new place in the left list with every page you saved. Click one to read your saved copy, even without internet.
- Saved pages now look the way they do in your browser, with their pictures. A Dark switch on top starts the way your Backmarks looks.
- Locked folders open with your fingerprint, on Macs with Touch ID. No password to choose, but you can still add one. The unlock page is clearer too.
- What's new: after an update, a small window tells you what changed. It shows once.

**Fixed**
- Very long lists scroll smoothly. Before, a fast scroll through tens of thousands of bookmarks could freeze the app and use a lot of memory.
- A locked folder inside another locked folder stays locked until you open it too.
- Lists stay put when you scroll to the very top or bottom. Before, the first bookmark could end up partly hidden.
- Control-click on a bookmark or a folder tile now opens its menu, like a right-click. Before, it opened the website or the folder.

**Good to know**
- Nothing changes in your links until you click Clean links yourself.
- Send to browsers puts archived bookmarks in a folder called Archive.
- Safari: after this update, macOS may take away Backmarks' permission to read your Safari bookmarks. To give it back: open System Settings > Privacy & Security > Full Disk Access, turn Backmarks off, then on again. If macOS asks to Quit & Reopen, click Later. Backmarks carries on by itself.

## 0.31.5 (December 26, 2026)

**Fixed**
- A folder that several browsers share is now listed once after the first Import. Libraries that already have the extra copies are cleaned up when you open them.
- Cmd+K (Quick find) and Cmd+Z (Undo) keep working after you press Return in a text box. After a wrong folder password, you can type again right away.
- Settings now says correctly how updates work: a new version downloads by itself, and Backmarks tells you before it restarts.

**Good to know**
- Safari: after this update, macOS may take away Backmarks' permission to read your Safari bookmarks. To give it back: open System Settings > Privacy & Security > Full Disk Access, turn Backmarks off, then on again. If macOS asks to Quit & Reopen, click Later. Backmarks carries on by itself.

## 0.31.4 (December 21, 2026)

**New**
- Send feedback: a speech bubble at the top of the window opens a new email to us, with the version number in the subject. Nothing is sent until you send it yourself.
- Updated user guide with new pictures.
- Newer video in the download.

**Fixed**
- Re-scan no longer uses its own suggestions to put a link into a subfolder you locked.
- Chrome, Replace everything: with a big library, the last step now says that Google can take days, or a few weeks, to copy it all to your account, and what to do meanwhile.

**Good to know**
- Includes 0.31.3, which wasn't released.
- Safari: after this update, macOS may take away Backmarks' permission to read your Safari bookmarks. To give it back: open System Settings > Privacy & Security > Full Disk Access, turn Backmarks off, then on again. If macOS asks to Quit & Reopen, click Later. Backmarks carries on by itself.

## 0.31.2 (December 11, 2026)

Includes everything made in 0.31.0 and 0.31.1, which weren't released.

**New: Send to browsers**
- Three ways to send your bookmarks back: put them in a Backmarks folder, add only what's missing, or replace everything.
- Chrome, Replace everything: delete the old bookmarks in Chrome, and Backmarks does the rest. It closes Chrome, puts your bookmarks in with their original dates, opens Chrome again and checks them. Then click Save in Account to put them in your Google account.
- Safari, Replace everything: a small panel in the corner shows one step at a time and moves on by itself. It asks first if you want the change on all your devices (iCloud) or only this Mac. If Safari has never used iCloud on this Mac, Backmarks does it all for you and keeps your Reading List.
- Empty folders are sent too. A switch in Settings turns that off.
- Only one Backmarks file per browser in Downloads. Older ones go to the Trash.
- A Back button on every choice window.

**New: backups**
- Settings > Backups: Put back in Chrome and Put back in Safari return a backup to the browser itself. (Put back in Chrome is brand new: please tell us how it goes.)
- Restore is now called Restore in Backmarks, so it's clear which is which.
- A put-back file is named with its backup's date and time.

**New: the rest**
- Updates download by themselves in the background. A 30-second countdown shows before Backmarks restarts, with Restart now and Later.
- New user guide for beginners, with pictures of where to click and a reminder to back up your browser first.

**Fixed**
- Safari keeps only one bookmark when several in a folder have the same name. Backmarks now numbers them, like "Recipes (2)", so none are lost.
- If Chrome's bookmarks can't be read, Backmarks says so. It never takes that for "empty".
- The steps no longer wait forever if a browser leaves something out. Backmarks tells you how many didn't arrive.

**Good to know**
- Bookmarks reach your phone and other devices through Google or Apple. They decide how fast; tens of thousands can take many hours.
- A Google account holds at most 100,000 bookmarks.
- Safari: after this update, macOS may take away Backmarks' permission to read your Safari bookmarks. To give it back: open System Settings > Privacy & Security > Full Disk Access, turn Backmarks off, then on again. If macOS asks to Quit & Reopen, click Later. Backmarks carries on by itself.

## 0.30.0 (December 8, 2026)

**New**
- Free version: Buy now and Enter serial are at the top of every page.
- The version number is in the installer's file name.

**Fixed**
- Bookmarks and folders you add by hand before your first import are kept.
- Quitting right after a change no longer loses that change.
- If the library file gets damaged, Backmarks opens the last good copy.
- Links in a locked folder no longer show inside the folder around it.
- "Import duplicates" off now stays off.
- Undo can no longer take back an import.
- Check links: with no internet, working links are no longer marked dead.
- Renaming a folder to a name that's already taken no longer mixes the two folders. Your website rules follow a renamed or moved folder.
- Ticked bookmarks are unticked when you switch folder or search.
- Accepting many suggestions at once is one Undo.
- Quick find: no more error when you press an arrow key and nothing was found.
- Empty Firefox folders come in. Dates in Pocket's HTML file are kept.
- Restoring a backup file keeps your serial.

## 0.29.3 (December 7, 2026)

**New since 0.27.1**
- Real creation dates for Safari bookmarks. No date anywhere? It says Unknown, never today.
- Updates from inside the app.
- Your number of duplicates, and two folders from your oldest bookmarks, on the first page.
- Import asks "merge or keep separate" for each browser, and "import fresh or only new" when you import again.
- Only the browsers you tick come in.
- Import finished accounts for every bookmark, browser by browser.
- Send to browsers checks every name, link and date in the file, and warns you if the browser has bookmarks Backmarks doesn't have yet.
- Safari: the Full Disk Access window opens by itself, and closes by itself when it's on.
- Clear library (a backup is made first).
- New user guide.

**Fixed**
- Add bookmark works on the Visit often page.
- Notes that run over several lines come in correctly from CSV files.

## 0.27.1 (December 1, 2026)

- First public version. (Its installer is no longer offered; please use a newer one.)
