# Incognito, Site Data and Profiles

Applications and websites: [Test Data](../test_data.md).

## Sign-in isolation between regular mode and Incognito

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Close all Incognito tabs if any are open.
2. Sign in to an account on the website in a regular tab.
3. Open the same website in Incognito.
4. Check the account sign-in status.
5. Return to the regular tab and reload the page.

### Expected Result

- The user is not signed in in Incognito.
- The user remains signed in in the regular tab.

---

## Closing all Incognito tabs

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Sign in to an account in Incognito.
2. Open another page in Incognito that is not present in regular browsing history.
3. Close all Incognito tabs.
4. Open a new Incognito tab and navigate to the website with the account.
5. Check regular browsing history.

### Expected Result

- The sign-in session is not preserved in the new Incognito session.
- The page visited only in Incognito is absent from the history.

---

## Downloading a file in Incognito

### Steps

1. Open a website in Incognito that is not present in regular browsing history.
2. Download a file from the website.
3. Close all Incognito tabs.
4. Find and open the downloaded file using Files.
5. Check browsing history in Vanadium.

### Expected Result

- The file is saved on the device and can be opened.
- The download page address is absent from browsing history.

---

## Clearing data for one site

### Preconditions

- Two different websites that support account sign-in are available.

### Steps

1. Sign in to accounts on both websites.
2. Open `Settings` → `Site settings` → `Data stored`.
3. Delete the data for the first website.
4. Reload both pages.

### Expected Result

- The user is signed out of the first website.
- The user remains signed in on the second website.

---

## Data isolation between owner and additional Android user profiles

### Preconditions

- An additional Android user profile exists.
- A website that supports account sign-in is available.

### Steps

1. In the owner profile, sign in to the website and bookmark the page.
2. Switch to the additional profile.
3. Open Vanadium and check the bookmarks.
4. Open the same website and check the account sign-in status.
5. Bookmark a different page.
6. Return to the owner profile and check the bookmarks.

### Expected Result

- Bookmarks and sign-in data do not carry over between profiles.
- Bookmarks are stored separately for each profile.

---

## Clearing history for a selected time range

### Preconditions

- Browsing history contains entries from different time periods.
- A saved bookmark exists.

### Steps

1. Open `History`.
2. Open `Delete browsing data`.
3. Select a time range that covers only some of the visits.
4. Select only `Browsing history` and tap `Delete data`.
5. Check the history and bookmarks.

### Expected Result

- Entries from the selected time range are deleted.
- Earlier entries are preserved.
- Bookmarks are preserved.

---

## Blocking third-party cookies

### Preconditions

- A cookie can be created on one website, and its availability can be checked in embedded content from the first website on another website.

### Steps

1. Allow third-party cookies in Vanadium settings.
2. Open the first website and create a cookie.
3. Open the second website and verify that the cookie is available in the embedded content.
4. Block third-party cookies.
5. Reload the second website.

### Expected Result

- The cookie is available in the embedded content when third-party cookies are allowed.
- The cookie is not available in the embedded content when third-party cookies are blocked.

---

## Sharing a session between multiple Incognito tabs

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Sign in to an account in Incognito.
2. Open the same website in another Incognito tab.
3. Check the account sign-in status.
4. Close the first Incognito tab.
5. Reload the second tab.

### Expected Result

- The user is signed in in the second tab.
- The user remains signed in in the second tab after closing the first tab.

---

## Clearing cookies without deleting bookmarks

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Sign in to an account on the website.
2. Bookmark the page.
3. Open `Delete browsing data`.
4. Select `All time` and leave only `Cookies and site data` selected.
5. Clear the data.
6. Open the website using the saved bookmark.

### Expected Result

- The bookmark is preserved and opens the correct page.
- The sign-in session is not preserved.

---

## Clearing local storage after closing Incognito

### Preconditions

- A page that allows saving and viewing data in browser local storage (`localStorage`) is available.

### Steps

1. Open the page in Incognito.
2. Save any text.
3. Close all Incognito tabs.
4. Open the page in a new Incognito tab.
5. Check the saved text.

### Expected Result

- The previously saved text is absent.

---

## Canceling deletion of site data

### Preconditions

- A website that supports account sign-in is available.
- A confirmation dialog is displayed when deleting site data.

### Steps

1. Sign in to an account on the website.
2. Open `Settings` → `Site settings` → `Data stored`.
3. Choose to delete the website's data.
4. Cancel deletion in the confirmation dialog.
5. Return to the website and reload the page.

### Expected Result

- The website's data is not deleted.
- The user remains signed in.

---

## Local storage isolation between different sites

### Preconditions

- Two different websites that allow saving and viewing data in `localStorage` are available.

### Steps

1. Open both websites in separate tabs.
2. Save different values on each website.
3. Reload both pages and check the saved values.
4. Delete the data for one website through Vanadium settings.
5. Reload both pages.

### Expected Result

- Each website displays only its own data.
- The data for the selected website is deleted.
- The other website's data is preserved.

---

## Tab persistence when switching Android user profiles

### Preconditions

- An additional Android user profile exists.

### Steps

1. Open a website in the owner profile.
2. Switch to the additional profile and open a different website in Vanadium.
3. Return to the owner profile without ending the additional profile's session.
4. Check the open tabs.
5. Switch to the additional profile and check the open tabs.

### Expected Result

- Each profile preserves its own tabs.
- Tabs do not carry over between profiles.

---

## Site permission persistence when clearing history

### Preconditions

- A website that requests microphone access is available.

### Steps

1. Open the website and deny microphone access.
2. Clear only browsing history.
3. Check `History`.
4. Check the website's microphone permission in Vanadium settings.

### Expected Result

- The browsing history entry for the website is deleted.
- The microphone permission remains denied.

---

## Opening a link from a regular tab in Incognito

### Preconditions

- A website that supports account sign-in and has a link to another page on the same site is available.

### Steps

1. Close all Incognito tabs if any are open.
2. Sign in to an account on the website in a regular tab.
3. Touch and hold a link to another page on the website.
4. Select `Open in Incognito tab`.
5. Check the opened tab.
6. Return to the original tab.

### Expected Result

- The page opens in Incognito.
- The sign-in session from regular mode does not carry over.
- The original tab remains open, and the user remains signed in.

---

## Independent site permissions in different Android user profiles

### Preconditions

- An additional Android user profile exists.
- A website that requests microphone access and allows checking audio recording is available.
- Vanadium has microphone permission at the Android level in both profiles.

### Steps

1. Open the website in the owner profile and deny microphone access.
2. Switch to the additional profile.
3. Open the same website and allow microphone access.
4. Check whether the microphone works.
5. Return to the owner profile and check the website's permission.

### Expected Result

- Microphone access is denied in the owner profile.
- The microphone is available in the additional profile.
- Changing the permission in one profile does not affect the other.

---

## Sign-in session persistence when clearing cache

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Sign in to an account on the website.
2. Open `Delete browsing data`.
3. Leave only `Cached images and files` selected.
4. Clear the data.
5. Return to the website and reload the page.

### Expected Result

- The user remains signed in.

---

## Adding a bookmark in Incognito

### Steps

1. Open a page in Incognito that is absent from history and bookmarks.
2. Bookmark the page.
3. Close all Incognito tabs.
4. Open `Bookmarks` and check the added bookmark.
5. Check `History`.

### Expected Result

- The bookmark is preserved.
- The visit to the page is absent from history.

---

## Requesting permission again after closing Incognito

### Preconditions

- A website that requests microphone access is available.
- Vanadium has microphone permission at the Android level.
- No microphone permission decision has been saved for the website.

### Steps

1. Close all Incognito tabs if any are open.
2. Open the website in Incognito and allow microphone access.
3. Close all Incognito tabs.
4. Open the same website in a new Incognito tab.
5. Request microphone access again.

### Expected Result

- The website requests microphone permission again.

---

## Deleting site data when its tab is closed

### Preconditions

- A website that supports account sign-in is available.

### Steps

1. Sign in to an account on the website.
2. Bookmark the page.
3. Close the tab.
4. Delete the website's data through Vanadium settings.
5. Open the website using the saved bookmark.

### Expected Result

- The bookmark opens the correct page.
- The sign-in session is not preserved.

---

## Local storage persistence after restarting the browser

### Preconditions

- A page that allows saving and viewing data in `localStorage` is available.

### Steps

1. Open the page in a regular tab.
2. Save any text.
3. Close Vanadium from the recent apps list.
4. Open Vanadium again.
5. Open the same page and check the saved text.

### Expected Result

- The previously saved text is displayed.

---

## Clearing site data for a site that supports offline mode

### Preconditions

- Two different websites that can work offline after the initial load using a service worker are available. Pages are not saved separately through the Vanadium menu or Reading list.
- Example websites: [Test Data](../test_data.md#site-data-and-offline).

### Steps

1. Open both websites with an internet connection and wait for the data needed for offline use to be ready.
2. Disconnect from the internet.
3. Open both websites in new tabs and verify that they are available offline.
4. Restore the internet connection.
5. Close the tabs for both websites.
6. Delete the data for the first website through Vanadium settings.
7. Disconnect from the internet without reopening the websites.
8. Open both websites.

### Expected Result

- The first website no longer loads previously stored offline content.
- The second website remains available offline.

---

## Clearing history without deleting downloaded files

### Preconditions

- A downloaded file and a browsing history entry for the website it was downloaded from exist.

### Steps

1. Open `Delete browsing data`.
2. Select a time range that covers the visit to the website and leave only `Browsing history` selected.
3. Clear the data.
4. Check the history.
5. Open the downloaded file from `Downloads`.

### Expected Result

- The browsing history entry for the website is deleted.
- The downloaded file is preserved and can be opened.

---

## Site data isolation between browsers

### Preconditions

- Another browser is installed.
- A website that supports signing in to an account without shared system sign-in is available.

### Steps

1. Sign in to an account on the website in Vanadium.
2. Open the same website in another browser in which this account has not been signed in before.
3. Check the sign-in status.
4. Sign in to the account in the other browser.
5. Delete the website's data in Vanadium.
6. Reload the page in both browsers.

### Expected Result

- The sign-in session does not carry over between browsers automatically.
- The sign-in session is not preserved in Vanadium after deleting the website's data.
- The user remains signed in in the other browser.

---

## Taking a screenshot in Incognito

### Preconditions

- The Android system screenshot method is used. If screen capture in Incognito can be allowed in browser settings, that permission is disabled.

### Steps

1. Open a website in a regular tab and take a screenshot.
2. Open a website with different content in Incognito and attempt to take a screenshot.
3. Check the screenshots.

### Expected Result

- The regular tab's content is visible in the screenshot.
- Taking a screenshot in Incognito is blocked or the Incognito tab's content is hidden in the screenshot.

---

## Screen recording in Incognito

### Preconditions

- Android system screen recording is available. If screen capture in Incognito can be allowed in browser settings, that permission is disabled.

### Steps

1. Open a website in Incognito.
2. Start screen recording through Android.
3. Scroll the page and follow a link.
4. Stop recording and open the resulting video.

### Expected Result

- Incognito page content is not visible in the recording.

---

## Screen recording while switching between regular and Incognito tabs

### Preconditions

- A regular tab and an Incognito tab with different content are open. If screen capture in Incognito can be allowed in browser settings, that permission is disabled.

### Steps

1. Start system screen recording in the regular tab.
2. Switch to Incognito and scroll the page.
3. Return to the regular tab and scroll the page.
4. Stop recording and view the video.

### Expected Result

- The recording displays the regular tab's content, and Incognito content is hidden.
- Incognito content does not appear in the recording during tab switches.

---

## Blocking site data storage

### Preconditions

- A website that saves a selected setting in the browser without requiring account sign-in, such as language or theme, is available.

### Steps

1. Open `Settings` → `Site settings` → `On-device site data` and allow sites to save data.
2. Open the website, change the selected setting, then close and reopen the website.
3. Check whether the selected setting is preserved.
4. Delete only this website's data through `Site settings` → `Data stored`.
5. Open `On-device site data` and block sites from saving data.
6. Open the website, change the setting again, then close and reopen the website.
7. Restore the original `On-device site data` setting.

### Expected Result

- When data storage is allowed, the selected website setting is preserved.
- When data storage is blocked, the website does not save the new value of the selected setting for the next visit.

---

## Closing tabs using Delete browsing data

### Preconditions

- One Vanadium window is open.
- There are no tabs that need to be kept.

### Steps

1. Open several websites in separate regular tabs.
2. Open `Settings` → `Privacy and security` → `Delete browsing data`.
3. Select `All time`.
4. Leave only `Tabs` selected.
5. Tap `Delete data`.
6. Check the tab list.
7. Open `History` and check browsing history entries.

### Expected Result

- Previously opened tabs are closed.
- Browsing history entries are preserved.
