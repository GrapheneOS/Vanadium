# Tabs, History and Bookmarks

Applications and websites: [Test Data](../test_data.md).

## Navigation in different tabs

### Steps

1. Open two different websites in separate tabs.
2. Follow a link in each tab.
3. In the second tab, go back to the previous page.
4. Switch to the first tab.

### Expected Result

- The previous page opens in the second tab.
- The first tab still displays the page opened via the link.

---

## Opening a link in a new tab

### Steps

1. Open a page with a link.
2. Touch and hold the link and select `Open in new tab`.
3. Switch to the new tab and check the page that opens.
4. Close the new tab.

### Expected Result

- The linked page opens in the new tab.
- The original tab remains open.

---

## Closing and restoring a tab

### Steps

1. Open two different pages in separate tabs.
2. Close one tab.
3. Open `Recent tabs` → `Recently closed`.
4. Restore the closed tab.

### Expected Result

- The closed tab is restored.
- The second tab remains open.

---

## Preserving tabs after a restart

### Preconditions

- `Close tabs on exit` is disabled in the browser settings.

### Steps

1. Open different websites in separate tabs.
2. Close Vanadium from the recent apps list.
3. Reopen Vanadium and open the tab list.

### Expected Result

- All previously open tabs are preserved and open the original pages.

---

## Editing a bookmark

### Preconditions

- A bookmark folder is available.

### Steps

1. Open a website and bookmark it.
2. In `Bookmarks`, open the bookmark menu and select `Edit`.
3. Change `Name` and select a different folder in `Folder`.
4. Close Vanadium from the recent apps list and reopen it.
5. Find the bookmark in the selected folder and open it.

### Expected Result

- The bookmark is saved with the new name in the selected folder.
- The original page opens.

---

## Exporting and importing bookmarks

### Preconditions

- An additional Android user profile is available that does not contain the bookmarks to be imported.

### Steps

1. Create several bookmarks in different folders.
2. Select `Export bookmarks` from the `Bookmarks` menu and save the file.
3. Transfer the exported file to the additional profile.
4. In the additional profile, open `Bookmarks`, select `Import bookmarks`, and select the exported file.
5. Check the imported bookmarks and open them.

### Expected Result

- The bookmark names and addresses are preserved.
- The folder structure is preserved if supported by the export format.

---

## Deleting a history entry

### Steps

1. Open two different websites and bookmark one page.
2. Open `History`.
3. Delete the entry for the bookmarked page.
4. Close and reopen the history.
5. Open the page from `Bookmarks`.

### Expected Result

- The deleted entry does not appear in history before the page is reopened.
- The entry for the second website is preserved.
- The bookmark is preserved and opens the original page.

---

## Moving a tab between groups

### Preconditions

- Two groups containing several tabs have been created.

### Steps

1. Open the first group.
2. Move one tab from the first group to the second.
3. Check the tabs in both groups and open the moved tab.

### Expected Result

- The tab is in the second group and no longer in the first.
- Its address remains unchanged.
- The remaining tabs stay in their original groups.

---

## Removing a tab from a group without closing it

### Steps

1. Combine two tabs into a group.
2. Remove one tab from the group without closing it.
3. Open both tabs.

### Expected Result

- Both tabs remain open.
- The selected tab is no longer part of the group.

---

## Opening a bookmark in Incognito

### Preconditions

- A website with access to a test account is available.

### Steps

1. Close all Incognito tabs if any are open.
2. Sign in to the website in a regular tab and bookmark the page.
3. Open `Bookmarks`, open the bookmark menu and select `Open in Incognito tab`.
4. Check the address and sign-in state.

### Expected Result

- The selected page opens in Incognito.
- The signed-in state from the regular session is not carried over.

---

## Deleting a bookmark folder

### Steps

1. Create two folders with different bookmarks.
2. Delete one folder.
3. Open a bookmark from the second folder.

### Expected Result

- The selected folder and its bookmarks are deleted.
- The second folder and its bookmarks are preserved.

---

## Preserving history and bookmarks when clearing the cache

### Steps

1. Open a website and bookmark it.
2. Clear only the browser cache.
3. Open the history and bookmark list.

### Expected Result

- The history entry for the website and the bookmark are preserved.

---

## Preserving history after closing a tab

### Steps

1. Open two different pages in separate regular tabs.
2. Close one tab.
3. Open `History`.

### Expected Result

- Visits to both pages appear in the history.

---

## Closing all regular tabs

### Steps

1. Open regular and Incognito tabs.
2. Go to the regular tab list.
3. Select `Close all tabs` from the menu.
4. Open the Incognito tab list.

### Expected Result

- All regular tabs are closed.
- Incognito tabs remain open.

---

## Desktop site for an individual website

### Steps

1. Open two websites whose mobile versions differ from their desktop versions.
2. Enable `Desktop site` only for the first website.
3. Reload both pages.

### Expected Result

- The first website displays the desktop version.
- The second website continues to display the mobile version.

---

## Deleting a single bookmark

### Steps

1. Create two bookmarks in the same folder.
2. Delete one bookmark.
3. Reopen the folder and open the second bookmark.

### Expected Result

- The selected bookmark is deleted.
- The second bookmark remains saved and opens the correct page.

---

## Opening a page from history

### Steps

1. Open two pages of the same website with different titles.
2. Close the tabs and open `History`.
3. Find the first visited page and open it.

### Expected Result

- The selected page opens, not the last visited page of that website.

---

## Closing one tab within a group

### Steps

1. Combine two tabs with different websites into a group.
2. Close one tab within the group.
3. Open the remaining tab.

### Expected Result

- Only the selected tab is closed.
- The second tab remains open.

---

## Bookmarks for two pages of the same website

### Steps

1. Bookmark two different pages of the same website.
2. Rename one bookmark.
3. Open both bookmarks in turn.

### Expected Result

- Only the name of the selected bookmark changes.
- Both pages open at their respective addresses.

---

## Clearing history without closing tabs

### Steps

1. Open two different websites in separate tabs.
2. Clear only browsing history using `Delete browsing data`.
3. Open the tab list and check both pages.

### Expected Result

- Browsing history is cleared.
- Both tabs remain open.

---

## Opening a link in the background without replacing the original tab

### Steps

1. Open a page with a link and scroll to the link.
2. Touch and hold the link and select `Open in new tab`.
3. Check the original page.
4. Switch to the new tab.

### Expected Result

- The original page remains active and its scroll position does not change.
- The linked page opens in the new tab.

---

## Renaming a group without changing its tabs

### Preconditions

- Two groups containing different tabs have been created.

### Steps

1. Rename one of the groups.
2. Exit the tab list and reopen it.
3. Check the names and contents of both groups.

### Expected Result

- Only the name of the selected group changes.
- All tabs remain in their original groups.

---

## Closing the last regular tab

### Steps

1. Close all regular tabs except one.
2. Close the remaining tab.
3. Open a new tab.
4. Enter a website address in the address bar and open it.

### Expected Result

- The closed tab is no longer displayed.
- The website opens in the new tab.

---

## Canceling bookmark editing

### Preconditions

- The bookmark editing screen allows changes to be canceled without saving.

### Steps

1. Open the menu of a saved bookmark and select `Edit`.
2. Change its name.
3. Cancel the changes and reopen the bookmark.

### Expected Result

- The bookmark name and address remain unchanged.

---

## Opening pages with identical titles from history

### Steps

1. Open two pages with identical titles but different URLs.
2. Remember or write down their addresses.
3. Open `History`.
4. Find and open the entry for the first visited page.
5. Check the address of the opened page.

### Expected Result

- Both pages appear in the history.
- The selected page opens.
- Its URL matches the original address.

---

## Finding a tab by its title

### Steps

1. Open two tabs with different titles.
2. Open the tab list and enter part of a title in `Search your tabs`.
3. Select the required tab.

### Expected Result

- The selected tab opens.
- The second tab remains open.

---

## Returning from the inactive tabs section

### Preconditions

- A tab is present in `inactive items`.

### Steps

1. Open the tab list and tap `inactive items`.
2. Select a tab from the inactive list.

### Expected Result

- The selected page opens.
- Other tabs remain open.

---

## Navigating from Recent tabs to History

### Steps

1. Open a website.
2. Open `Recent tabs`.
3. In the `Recently closed` section, tap `Show full history`.
4. Find the visited website.

### Expected Result

- `History` opens and the visited website appears in the history.

---

## Viewing saved bookmark fields from the notification

### Steps

1. Open a page that is not yet bookmarked.
2. Open the menu and tap the star.
3. Tap the `Bookmark saved` message.
4. On the `Edit bookmark` screen, check `Name`, `URL` and `Folder`.

### Expected Result

- The editing screen opens for the bookmark that was just added.
- The name, address and folder match the saved entry.

---

## Opening a page from Reading list

### Preconditions

- A saved page is present in Reading list.

### Steps

1. Open `Bookmarks` → `Reading list`.
2. Tap the saved page.

### Expected Result

- The selected page opens.

---

## Changing and preserving read status

### Preconditions

- Reading list contains two unread pages.

### Steps

1. Open `Bookmarks` → `Reading list`.
2. Open the menu of the first page and select `Mark as read`.
3. Close Vanadium from the recent apps list and reopen it.
4. Reopen Reading list and check the status of the pages.
5. Open the menu of the first page and select `Mark as unread`.

### Expected Result

- The first page moves to the `Read` section.
- The status is preserved after relaunching the browser.
- Selecting `Mark as unread` returns the page to the unread section.
- The status of the second page remains unchanged.

---

## Deleting a page from Reading list

### Preconditions

- Reading list contains several saved pages.

### Steps

1. Open `Bookmarks` → `Reading list`.
2. Open the menu of one page.
3. Select `Delete`.

### Expected Result

- The selected page is deleted.
- The remaining pages stay in the list.

---

## Restoring the correct tab from Recently closed

### Preconditions

- Two regular tabs are open with identical titles and different addresses.

### Steps

1. Close both tabs in turn.
2. Open `Recent tabs` → `Recently closed`.
3. Select the last closed tab and check its address.
4. Check the open tab list.

### Expected Result

- Only the selected tab is restored, with its original address.

---

## Undoing closure of a tab group

### Preconditions

- A group containing several tabs and one tab outside the group are open.

### Steps

1. Open the group menu and select `Close group`.
2. Tap `Undo` in the group closure message.
3. Open the restored group and check all its tabs.
4. Check the tab outside the group.

### Expected Result

- After `Close group`, the group disappears from the open tab list.
- After `Undo`, the group returns with all its original tabs.
- The tab outside the group remains open.

---

## Merging tab groups

### Preconditions

- Two groups containing several tabs have been created.

### Steps

1. Open the tab list.
2. Drag one group onto the other.
3. Open the merged group.
4. Check its tabs.

### Expected Result

- The two groups are merged into one.
- All tabs from both groups are preserved.
- The separate original groups are no longer displayed.

---

## Adding a page to Reading list without following its link

### Steps

1. Open a page with a link.
2. Touch and hold the link.
3. Select `Add to reading list`.
4. Open `Bookmarks` → `Reading list`.

### Expected Result

- The `Added to reading list` message appears.
- The original page remains open.
- The linked page is added to Reading list.

---

## Opening a link in a new tab in a group

### Steps

1. Open a page with a link in a tab outside a group.
2. Touch and hold the link and select `Open in new tab in group`.
3. Open the tab list and check the created group.

### Expected Result

- A group is created containing the original and new tabs.
- The linked page opens in the new tab.
- The original page remains open.

---

## Creating a group by dragging two tabs together

### Steps

1. Open two different websites in separate tabs.
2. Open the tab list and drag one tab onto the other.
3. Enter a name and select a color in the `New tab group` dialog.
4. Tap `Done`.

### Expected Result

- A group is created with the selected name and color.
- Both tabs are in the created group.

---

## Changing the color of an existing group

### Preconditions

- Two tab groups with different colors have been created.

### Steps

1. Open the menu of the first group and change its color.
2. Check both groups.

### Expected Result

- Only the first group's color changes.
- The group names and their tabs remain unchanged.

---

## Undoing closure of a single tab from the tab grid

### Steps

1. Open two different websites in separate tabs.
2. Open the tab list and close one tab.
3. Tap `Undo` in the closure message.
4. Open the restored tab.

### Expected Result

- The tab is restored with its original page.
- The second tab remains open.

---

## Selecting all tabs within a single group

### Preconditions

- A group containing several tabs and a tab outside the group are open.

### Steps

1. Open the group and enter tab selection mode.
2. Select all tabs in the group.
3. Check the selected tabs.
4. Clear the selection.

### Expected Result

- All tabs in the open group are selected.
- The tab outside the group is not selected.
- No tabs are selected after clearing the selection.

---

## Closing selected tabs without closing the remaining group tabs

### Preconditions

- A group containing several tabs has been created.

### Steps

1. Open the group and enter tab selection mode.
2. Select some tabs, leaving at least one unselected.
3. Choose the action to close the selected tabs.
4. Check the remaining tabs.

### Expected Result

- Only the selected tabs are closed.
- The remaining tabs stay open.

---

## Canceling and confirming group deletion

### Preconditions

- Two groups containing different tabs have been created.

### Steps

1. Open the menu of the first group and select `Delete group`.
2. If a confirmation dialog appears, tap `Cancel` and check the group. Select `Delete group` again and confirm deletion. If the dialog does not appear, proceed to the next step.
3. Check the tab list and the second group.

### Expected Result

- Canceling deletion, when the dialog is available, preserves the first group and its tabs.
- After deletion, the first group and its tabs are absent.
- The second group remains unchanged.

---

## Ungrouping an entire tab group without closing tabs

### Preconditions

- A group containing several tabs has been created.

### Steps

1. Open the tab list.
2. Select `Ungroup` from the group menu.
3. If a confirmation dialog appears, confirm the action.
4. Check the tab list.

### Expected Result

- The group is no longer displayed.
- All its tabs remain open separately.

---

## Bookmarking only selected tabs in a group

### Preconditions

- A group containing several tabs whose pages are not yet bookmarked has been created.

### Steps

1. Open the group and enter tab selection mode.
2. Select some tabs, leaving at least one unselected.
3. Bookmark the selected tabs.
4. Open `Bookmarks` and check the added pages.

### Expected Result

- Only the selected pages are added.
- All tabs in the group remain open.

---

## Restoring all inactive tabs

### Preconditions

- Several tabs are present in `inactive items`.

### Steps

1. Open `inactive items`.
2. Select `Restore all` from the menu.
3. Open the active tab list and check the restored tabs.

### Expected Result

- All inactive tabs return to the active tab list and open at their original addresses.
- The restored tabs are no longer displayed among inactive tabs.

---

## Clearing the selection in the inactive tabs section

### Preconditions

- Several tabs are present in `inactive items`.

### Steps

1. Open `inactive items` and select `Select items`.
2. Select some tabs.
3. Exit selection mode.
4. Select `Select items` again.

### Expected Result

- The previous selection is cleared.
- All inactive tabs remain in the list.

---

## Closing all inactive tabs without closing active tabs

### Preconditions

- Several tabs are present in `inactive items`. An active tab is open.

### Steps

1. Open `inactive items`.
2. Tap `Close all`.
3. If a confirmation dialog appears, confirm closure.
4. Open the active tab list.

### Expected Result

- All inactive tabs are closed.
- The active tab remains open.

---

## Opening a saved group after Undo disappears

### Preconditions

- A group containing several tabs has been created.

### Steps

1. Select `Close group` from the group menu.
2. Wait for the message with `Undo` to disappear.
3. Open the saved groups screen (the four-square icon).
4. Select `Open` from the closed group's menu.
5. Check the restored group's tabs.

### Expected Result

- The group appears in the open tab list again.
- All original tabs in the group are restored.

---

## Deleting a closed group from the saved groups list

### Preconditions

- Two closed groups are present in the saved groups list.

### Steps

1. Open the saved groups list.
2. Select `Delete` from the first group's menu.
3. If a confirmation dialog appears, confirm deletion.
4. Check the list and open the second group.

### Expected Result

- The first group is deleted.
- The second group opens with all its tabs.

---

## Pinning and unpinning an individual tab

### Steps

1. Open two different websites in separate tabs.
2. Open the tab list.
3. Select `Pin tab` from the first tab's menu.
4. Verify that the tab is pinned, then unpin it.
5. Check both tabs.

### Expected Result

- The selected tab can be pinned and unpinned.
- The second tab remains unchanged.
- Both pages remain open.

---

## Undoing a tab group merge

### Preconditions

- Two groups containing several tabs have been created.

### Steps

1. Drag one group onto the other.
2. Tap `Undo` in the merge message.
3. Check both groups.

### Expected Result

- The original groups are restored.
- All tabs remain in their original groups.

---

## Editing the title of a page in Reading list

### Preconditions

- Reading list contains a saved page.

### Steps

1. Open `Bookmarks` → `Reading list`.
2. Open the menu of the saved page and select `Edit`.
3. Change `Name` and return to Reading list.
4. Open the renamed page.

### Expected Result

- The new title is displayed.
- The page opens at its original address.

---

## Moving a page between Reading list and bookmarks

### Preconditions

- Reading list contains a page that is not in regular bookmarks.

### Steps

1. Open the entry's menu in Reading list and select `Move to...`.
2. Select `Mobile bookmarks` and tap `Move here`.
3. Check Reading list and Mobile bookmarks.
4. Open the moved bookmark's menu, select `Move to...` → `Reading list` and confirm the move.
5. Check both sections.

### Expected Result

- After each move, the entry appears in the selected section and disappears from its previous section.
- The page title and address are preserved.

---

## Finding pages in bookmarks and Reading list

### Preconditions

- Regular bookmarks and Reading list contain pages with a common word in their titles, as well as entries without this word in their title or address.

### Steps

1. Open `Bookmarks`.
2. Enter the common word in `Search your bookmarks`.
3. Check the results and clear the search field.

### Expected Result

- Matching entries from both sections appear in the results.
- Entries that do not match the query are not displayed.

---

## Changing the status of multiple pages in Reading list

### Preconditions

- Reading list contains several unread pages.

### Steps

1. Open Reading list.
2. Tap `Select` in one entry's menu and select some unread entries, leaving at least one unselected.
3. Tap `Mark as read` in the selection menu.
4. Select the same entries in the `Read` section and tap `Mark as unread`.

### Expected Result

- The selected entries move to the `Read` section and then back to the unread section.
- The status of the remaining pages does not change.

---

## Opening a Reading list page in a new tab and in Incognito

### Preconditions

- Reading list contains a saved page.

### Steps

1. Open the menu of the saved page and select `Open in new tab`.
2. Check the opened tab and its address.
3. Reopen Reading list, open the menu of the same entry and select `Open in Incognito tab`.
4. Check the opened tab.

### Expected Result

- The page opens at its original address in a new regular tab.
- The second action opens the page in Incognito.

---

## Importing bookmarks from another browser

### Preconditions

- A bookmark file with folders, exported from another browser, is available.
- Vanadium already contains saved bookmarks.

### Steps

1. Open `Bookmarks`.
2. Select `Import bookmarks` from the menu.
3. Select the bookmark file.
4. Check the imported bookmarks and folders.
5. Open several imported bookmarks.

### Expected Result

- The bookmarks are imported successfully.
- Names, addresses and folder structure are preserved.
- The imported bookmarks open the corresponding pages.
- Previously saved Vanadium bookmarks are not deleted.

---

## Exporting Vanadium bookmarks for another browser

### Preconditions

- Another browser that supports bookmark file import is available. Vanadium contains bookmarks saved in different folders.

### Steps

1. Open `Bookmarks` in Vanadium and select `Export bookmarks`.
2. Save the file and import it into the other browser.
3. Check the imported bookmark names, addresses and folders.
4. Open several imported pages.

### Expected Result

- The other browser accepts the exported file if it supports the file format.
- Names, addresses and folder structure are preserved.
- The original Vanadium bookmarks remain unchanged.

---

## Importing bookmarks with identical names and different URLs

### Preconditions

- A bookmark file from another browser is available. It contains pages with identical titles but different URLs.

### Steps

1. Import the file using `Bookmarks` → `Import bookmarks`.
2. Find the bookmarks with identical names.
3. Open them in turn and compare their addresses with the originals.

### Expected Result

- All pages with different addresses are imported.
- Identical names do not cause entries to be replaced or deleted.
- Each bookmark opens the corresponding page.

---

## Importing bookmarks with non-Latin characters

### Preconditions

- A file exported from another browser is available containing bookmark and folder names with Cyrillic characters, CJK characters and special characters.

### Steps

1. Import the file using `Import bookmarks`.
2. Compare the folder and bookmark names with the originals.
3. Open several imported bookmarks.

### Expected Result

- Characters are displayed without distortion.
- Names and addresses are preserved.
- The bookmarks open their corresponding pages.

---

## Importing a large number of bookmarks

### Preconditions

- A file exported from another browser with a large, known number of bookmarks is available. Vanadium already contains bookmarks that are not in the imported file.

### Steps

1. Record the number of bookmarks in the file and the number of existing Vanadium bookmarks.
2. Import the file using `Import bookmarks`.
3. Check the number of added entries and the preserved original bookmarks.
4. Open several imported pages from different folders.

### Expected Result

- The import completes without the browser crashing or freezing.
- All unique entries from the file are available.
- Existing bookmarks are preserved and Vanadium continues to work.

---

## Importing nested bookmark folders

### Preconditions

- A file from another browser with folders, nested folders and bookmarks at different levels is available.

### Steps

1. Import the file using `Import bookmarks`.
2. Open the imported folders and nested folders.
3. Compare the folder structure, bookmark names and addresses with the originals.
4. Open bookmarks at different nesting levels.

### Expected Result

- The structure of folders and nested folders is preserved.
- The bookmarks are in their corresponding folders and open the original pages.

---

## Importing a corrupted bookmark file

### Preconditions

- A corrupted bookmark file containing no valid entries is available. Vanadium already contains bookmarks.

### Steps

1. Open `Bookmarks` and select `Import bookmarks`.
2. Select the corrupted file.
3. Check the import result, existing bookmarks and whether a page can be opened.

### Expected Result

- Invalid entries are not added.
- Existing bookmarks are not modified or deleted.
- Vanadium continues to work without crashing.
