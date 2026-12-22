# Updates and Recovery

Applications and websites: [Test Data](../test_data.md).

**Application recovery**

Run these checks regardless of whether an update is available.

## Preserving data after a device reboot

### Steps

1. Save a bookmark and download a file.
2. Reboot and unlock the device.
3. Disconnect from the internet.
4. Open the downloaded file from Downloads and Files.
5. Restore the internet connection, open the saved bookmark and navigate to another page.

### Expected Result

- The bookmark and file are preserved after the reboot.
- The downloaded file opens offline.
- After the connection is restored, the bookmark and new pages open.

---

## Returning to Vanadium after switching networks

### Preconditions

- Different internet connections are available.

### Steps

1. Open a website in Vanadium.
2. Send the app to the background and switch to another internet connection.
3. Return to Vanadium.
4. Reload the page and follow a link.

### Expected Result

- The previously open tab is available after returning.
- Reloading the page and following the link work.

---

## Relaunching Vanadium after a force stop

### Steps

1. Open a website and save a bookmark.
2. Use Force stop for Vanadium in Android settings.
3. Relaunch Vanadium.
4. Open the saved bookmark and navigate to another page.

### Expected Result

- Vanadium launches.
- The bookmark is preserved and web pages open.

---

## WebView after a force stop of the app

### Preconditions

- An app that opens web pages within WebView is available.

### Steps

1. Open a page inside the app.
2. Use Force stop for the app in Android settings.
3. Relaunch the app.
4. Open a page in WebView and follow a link.

### Expected Result

- The app launches.
- WebView pages open and navigation works.

---

## Returning to Vanadium after locking the device

### Steps

1. Open a website in a regular tab.
2. Lock and unlock the device.
3. Return to Vanadium.
4. Follow a link on the open page.

### Expected Result

- The page is available after unlocking the device.
- The link opens.

---

**Additional checks - Vanadium Browser and WebView updates**

These checks are not part of the mandatory quick regression. Run them when compatible previous and new builds and a supported update method without clearing data are available. If a release requires specific data or settings to be reset, follow the documented behavior. Prepare data before the update and verify it after a single update of the relevant component. When checking Network permission denial, deny it after preparing the other data and restore it before checks that require internet access.

## Verifying Vanadium Browser and WebView versions after an update

### Steps

1. Check the Vanadium Browser and Vanadium System WebView versions before updating.
2. Check the selected WebView provider in Developer options → WebView implementation.
3. Update the relevant component.
4. Check the versions and selected provider after the update.
5. Open a website in Vanadium and a page inside a WebView app.

### Expected Result

- The versions match the installed update.
- Vanadium System WebView remains the selected provider.
- Browser and WebView open web pages.

---

## Preserving tabs, bookmarks and history after an update

### Preconditions

- `Close tabs on exit` is disabled in browser settings.

### Steps

1. Before updating, open several pages in regular tabs and save a bookmark.
2. Verify that previously visited pages are listed in History.
3. Update Vanadium without clearing data.
4. Open the tab list, Bookmarks and History.
5. Open the previously saved bookmark and navigate to another page.

### Expected Result

- Regular tabs, the bookmark and history are preserved.
- The bookmark and new pages open.

---

## Closed Incognito tabs after an update

### Steps

1. Before updating, open a website in Incognito that has not previously been opened in regular mode.
2. Close all Incognito tabs.
3. Update Vanadium.
4. Check the Incognito tab list and regular History.

### Expected Result

- Closed Incognito tabs are not restored.
- The site visited in Incognito is absent from regular history.

---

## Preserving downloaded files after an update

### Steps

1. Before updating, download a file and open it.
2. Update Vanadium without clearing data.
3. Open the file from Downloads and the Files app.

### Expected Result

- The download entry and file are preserved.
- The file opens and its contents are unchanged.

---

## Preserving and changing site permissions after an update

### Preconditions

- A permission decision allowing or denying access for a site is saved before the update.

### Steps

1. Check the saved permission in Site settings.
2. Update Vanadium.
3. Check the permission in Site settings.
4. Change it to the opposite setting.
5. Close and reopen Vanadium, then check the setting.

### Expected Result

- The previous permission decision is preserved after the update.
- The new decision is preserved after relaunching the app.

---

## Preserving the search engine after an update

### Steps

1. Before updating, select another available search engine in Settings → Search engine.
2. Update Vanadium.
3. Check the selected search engine and perform a search from the address bar.
4. Restore the original search engine.

### Expected Result

- The selected search engine is preserved.
- Searches use that search engine.

---

## Preserving tab groups after an update

### Preconditions

- Tab groups with distinct names and contents exist.
- `Close tabs on exit` is disabled in browser settings.

### Steps

1. Before updating, check group names and the pages within them.
2. Update Vanadium.
3. Open the tab list and check the groups.
4. Open one of the tabs in a group.

### Expected Result

- Group names and the pages within them are preserved.
- Tabs in groups are accessible.

---

## Preserving sign-in state after an update

### Preconditions

- The user is signed in to a website in a regular Vanadium tab before the update.

### Steps

1. Update Vanadium without clearing data.
2. Open the same website and check the sign-in state.

### Expected Result

- The user remains signed in unless the website has ended the session itself.

---

## Preserving denied Network permission after an update

### Steps

1. Before updating, deny Network permission for Vanadium in Android settings.
2. Update Vanadium.
3. Check the permission state and try to open a page that has not been visited before.
4. Grant Network permission and reopen the page.

### Expected Result

- Network permission remains denied after the update.
- When permission is denied, the new page does not open.
- After granting permission, the page opens.

---

## WebView after an update

### Preconditions

- An app that opens web pages within WebView is available.

### Steps

1. Before updating WebView, open a page inside the app.
2. Update WebView.
3. Reopen the app and follow a link to another page.
4. Return to the previous page.

### Expected Result

- Pages open inside the app after the update.
- Navigation between pages works.

---
