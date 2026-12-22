# Vanadium - Regression Checklist

Select the sections affected by the changes. Detailed steps are available in the Test Case links. Checks requiring specific conditions are listed in [Additional Checks](additional_checks.md).

## Launch and Navigation

### Launch and Address Bar

- [ ] Complete the welcome screen on first launch and open a website. [Test Case](../test_suites/launch_navigation.md#opening-a-website-on-first-launch)
- [ ] Verify that the welcome screen does not appear on subsequent launches. [Test Case](../test_suites/launch_navigation.md#relaunching-after-completing-the-welcome-screen)
- [ ] Perform a search, then enter the full HTTPS address manually and verify that the correct website opens. [Test Case](../test_suites/launch_navigation.md#searching-and-entering-an-address)
- [ ] Search using a multiword query. [Test Case](../test_suites/launch_navigation.md#searching-with-a-multiword-query)
- [ ] Open a URL pasted from the clipboard and check its parameters. [Test Case](../test_suites/launch_navigation.md#pasting-a-url-with-encoded-parameters)
- [ ] Copy the full URL with parameters and a fragment. [Test Case](../test_suites/launch_navigation.md#copying-the-page-address)
- [ ] Open websites with domain names in different scripts using Unicode and Punycode, including right-to-left scripts. Verify that both addresses for each website open the same page. [Test Case](../test_suites/launch_navigation.md#opening-a-website-with-an-internationalized-domain-name)
- [ ] Open a saved bookmark using the address bar suggestion. [Test Case](../test_suites/launch_navigation.md#bookmark-suggestions-in-the-address-bar)
- [ ] Change the search engine and verify that it works after restarting the browser. [Test Case](../test_suites/launch_navigation.md#changing-the-search-engine)
- [ ] Cancel editing the address and verify that the original page remains open. [Test Case](../test_suites/launch_navigation.md#canceling-address-entry)
- [ ] Copy a long URL in a narrow window and verify that the address is not truncated. [Test Case](../test_suites/launch_navigation.md#copying-a-long-url-in-a-narrow-window)
- [ ] Change one URL parameter and verify that the remaining parts of the address remain unchanged. [Test Case](../test_suites/launch_navigation.md#changing-a-url-parameter)
- [ ] Clear the address bar and try to search without entering text. Verify that no new page opens. [Test Case](../test_suites/launch_navigation.md#submitting-an-empty-query)
- [ ] Search for the entered query without selecting the suggested result. [Test Case](../test_suites/launch_navigation.md#searching-without-selecting-a-suggestion)

### Page Navigation

- [ ] Verify the final page address after a redirect. [Test Case](../test_suites/launch_navigation.md#navigation-after-a-redirect)
- [ ] Verify back navigation after a redirect. [Test Case](../test_suites/launch_navigation.md#navigation-after-a-redirect)
- [ ] Verify forward navigation after going back. [Test Case](../test_suites/launch_navigation.md#navigation-after-a-redirect)
- [ ] Reload the page after a redirect and verify the final address. [Test Case](../test_suites/launch_navigation.md#navigation-after-a-redirect)
- [ ] Stop loading a page and open another page. [Test Case](../test_suites/launch_navigation.md#stopping-page-loading)
- [ ] Follow a link to a page section, copy the URL and open that section in a new tab. [Test Case](../test_suites/launch_navigation.md#opening-a-link-to-a-page-section)
- [ ] Follow a link on a long page, go back and check the scroll position. [Test Case](../test_suites/launch_navigation.md#preserving-scroll-position-when-going-back)
- [ ] Dismiss the third-party app chooser when opening a link and verify that other links on the original page work. [Test Case](../test_suites/launch_navigation.md#canceling-opening-a-link-in-another-app)
- [ ] Open a link preview using `Preview page` and close it without opening a new tab. [Test Case](../test_suites/launch_navigation.md#previewing-a-link)

### Page View and Search

- [ ] Find text using `Find in page` and navigate between matches. [Test Case](../test_suites/launch_navigation.md#finding-text-on-a-page)
- [ ] Search for text that does not appear on the page. [Test Case](../test_suites/launch_navigation.md#finding-text-on-a-page)
- [ ] Enable and disable `Desktop site`. [Test Case](../test_suites/launch_navigation.md#mobile-and-desktop-versions-of-a-website)
- [ ] Find text on a page, change the query to text that does not appear on the page, and return to the original query. [Test Case](../test_suites/launch_navigation.md#repeating-a-find-in-page-search)
- [ ] Open and close Reading mode and check the content of the current page. [Test Case](../test_suites/launch_navigation.md#enabling-and-disabling-reading-mode)
- [ ] Enable `Desktop site`, switch to another tab, return and verify that the setting is preserved. [Test Case](../test_suites/launch_navigation.md#preserving-desktop-site-when-switching-tabs)
- [ ] Verify find-in-page searches in two tabs with different content. [Test Case](../test_suites/launch_navigation.md#finding-text-after-switching-tabs)
- [ ] Zoom in and out using gestures. [Test Case](../test_suites/launch_navigation.md#page-zoom)

- [ ] Copy a link address using `Copy link address`, paste it into a text field and check the URL. [Test Case](../test_suites/launch_navigation.md#copying-a-link-from-the-context-menu)

## Tabs, History and Bookmarks

### Tabs

- [ ] Open a new tab and switch to it. [Test Case](../test_suites/tabs_bookmarks.md#navigation-in-different-tabs)
- [ ] Select `Open in new tab`, verify that the original page remains active, then open the new tab and check its address. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-link-in-a-new-tab), [Test Case](../test_suites/tabs_bookmarks.md#opening-a-link-in-the-background-without-replacing-the-original-tab)
- [ ] Verify independent navigation history in different tabs. [Test Case](../test_suites/tabs_bookmarks.md#navigation-in-different-tabs)
- [ ] Close a tab and restore it from recently closed tabs. [Test Case](../test_suites/tabs_bookmarks.md#closing-and-restoring-a-tab)
- [ ] With `Close tabs on exit` disabled, verify that regular tabs are preserved after restarting the browser. [Test Case](../test_suites/tabs_bookmarks.md#preserving-tabs-after-a-restart)
- [ ] Close all regular tabs and verify that Incognito tabs remain open. [Test Case](../test_suites/tabs_bookmarks.md#closing-all-regular-tabs)
- [ ] Enable `Desktop site` for one website and verify the mobile version of another website. [Test Case](../test_suites/tabs_bookmarks.md#desktop-site-for-an-individual-website)
- [ ] Close the last regular tab, open a new tab and open a website by entering its address. [Test Case](../test_suites/tabs_bookmarks.md#closing-the-last-regular-tab)
- [ ] Find a tab using `Search your tabs` and open the required address. [Test Case](../test_suites/tabs_bookmarks.md#finding-a-tab-by-its-title)
- [ ] Restore the correct tab from `Recently closed` among tabs with identical titles. [Test Case](../test_suites/tabs_bookmarks.md#restoring-the-correct-tab-from-recently-closed)
- [ ] Close a tab and undo closure using `Undo`. Check its address. [Test Case](../test_suites/tabs_bookmarks.md#undoing-closure-of-a-single-tab-from-the-tab-grid)
- [ ] Pin and unpin a tab without affecting other tabs. [Test Case](../test_suites/tabs_bookmarks.md#pinning-and-unpinning-an-individual-tab)

### Tab Groups

- [ ] Close one tab within a group and verify that the remaining tabs are preserved. [Test Case](../test_suites/tabs_bookmarks.md#closing-one-tab-within-a-group)
- [ ] Move a tab from one group to another and open it at its original address. [Test Case](../test_suites/tabs_bookmarks.md#moving-a-tab-between-groups)
- [ ] Rename a group and verify that its tabs remain unchanged. [Test Case](../test_suites/tabs_bookmarks.md#renaming-a-group-without-changing-its-tabs)
- [ ] Undo closure of a group and verify that its tabs are restored and the tab outside the group is preserved. [Test Case](../test_suites/tabs_bookmarks.md#undoing-closure-of-a-tab-group)
- [ ] Create a group using `Open in new tab in group`. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-link-in-a-new-tab-in-a-group)
- [ ] Create a group by dragging tabs together, enter a name and select a color. [Test Case](../test_suites/tabs_bookmarks.md#creating-a-group-by-dragging-two-tabs-together)
- [ ] Merge two tab groups by dragging and verify that all tabs are preserved. [Test Case](../test_suites/tabs_bookmarks.md#merging-tab-groups)
- [ ] Undo the group merge using `Undo` and verify that the original groups are restored. [Test Case](../test_suites/tabs_bookmarks.md#undoing-a-tab-group-merge)
- [ ] Change the color of the selected group and check the other group. [Test Case](../test_suites/tabs_bookmarks.md#changing-the-color-of-an-existing-group)
- [ ] Select all tabs in a group, clear the selection and verify that no tabs are selected. [Test Case](../test_suites/tabs_bookmarks.md#selecting-all-tabs-within-a-single-group)
- [ ] Close only the selected tabs in a group and verify that the remaining tabs stay open. [Test Case](../test_suites/tabs_bookmarks.md#closing-selected-tabs-without-closing-the-remaining-group-tabs)
- [ ] If a confirmation dialog appears when deleting a group, cancel deletion and check its tabs. [Test Case](../test_suites/tabs_bookmarks.md#canceling-and-confirming-group-deletion)
- [ ] Confirm group deletion and verify that the other group remains. [Test Case](../test_suites/tabs_bookmarks.md#canceling-and-confirming-group-deletion)
- [ ] Ungroup tabs using `Ungroup` without closing them. [Test Case](../test_suites/tabs_bookmarks.md#ungrouping-an-entire-tab-group-without-closing-tabs)
- [ ] Remove one tab from a group without closing it. [Test Case](../test_suites/tabs_bookmarks.md#removing-a-tab-from-a-group-without-closing-it)
- [ ] Bookmark only the selected tabs in a group. [Test Case](../test_suites/tabs_bookmarks.md#bookmarking-only-selected-tabs-in-a-group)
- [ ] Restore a saved group using `Open` after the `Undo` button disappears. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-saved-group-after-undo-disappears)
- [ ] Delete one saved group and open another. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-closed-group-from-the-saved-groups-list)

### Inactive Tabs

- [ ] Open a tab from `inactive items`. [Test Case](../test_suites/tabs_bookmarks.md#returning-from-the-inactive-tabs-section)
- [ ] Restore all inactive tabs using `Restore all` and check their addresses. [Test Case](../test_suites/tabs_bookmarks.md#restoring-all-inactive-tabs)
- [ ] Select inactive tabs using `Select items`, cancel the selection and verify that the tabs remain in the list. [Test Case](../test_suites/tabs_bookmarks.md#clearing-the-selection-in-the-inactive-tabs-section)
- [ ] Close all inactive tabs using `Close all` and verify that the active tab remains open. [Test Case](../test_suites/tabs_bookmarks.md#closing-all-inactive-tabs-without-closing-active-tabs)

### History

- [ ] Find a visited page in history and open it. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-page-from-history)
- [ ] Delete one history entry and verify that the other entries are preserved. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-history-entry)
- [ ] Clear only the cache and verify that browsing history is preserved. [Test Case](../test_suites/tabs_bookmarks.md#preserving-history-and-bookmarks-when-clearing-the-cache)
- [ ] Clear only history and verify that open tabs are preserved. [Test Case](../test_suites/tabs_bookmarks.md#clearing-history-without-closing-tabs)
- [ ] Open the correct page from history among pages with identical titles. [Test Case](../test_suites/tabs_bookmarks.md#opening-pages-with-identical-titles-from-history)
- [ ] Navigate from `Recent tabs` to history using `Show full history`. [Test Case](../test_suites/tabs_bookmarks.md#navigating-from-recent-tabs-to-history)
- [ ] Close one of several tabs and verify that visits to both pages are preserved in history. [Test Case](../test_suites/tabs_bookmarks.md#preserving-history-after-closing-a-tab)

### Bookmarks

- [ ] Bookmark a page and open it. [Test Case](../test_suites/tabs_bookmarks.md#editing-a-bookmark)
- [ ] Rename a bookmark and find it by its new name. [Test Case](../test_suites/tabs_bookmarks.md#editing-a-bookmark)
- [ ] Move a bookmark to another folder. [Test Case](../test_suites/tabs_bookmarks.md#editing-a-bookmark)
- [ ] Delete one bookmark and verify that the remaining bookmarks are preserved. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-single-bookmark)
- [ ] Export bookmarks, import them in a profile that does not contain those bookmarks, and check their contents. [Test Case](../test_suites/tabs_bookmarks.md#exporting-and-importing-bookmarks)
- [ ] Import bookmarks from another browser and check names, addresses, folders and preservation of existing bookmarks. [Test Case](../test_suites/tabs_bookmarks.md#importing-bookmarks-from-another-browser)
- [ ] Export bookmarks from Vanadium, import them into another browser that supports the format, and check the entries. [Test Case](../test_suites/tabs_bookmarks.md#exporting-vanadium-bookmarks-for-another-browser)
- [ ] Import bookmarks with identical names and different addresses and check all imported URLs. [Test Case](../test_suites/tabs_bookmarks.md#importing-bookmarks-with-identical-names-and-different-urls)
- [ ] Import bookmarks with non-Latin and special characters in their names and check their display and URLs. [Test Case](../test_suites/tabs_bookmarks.md#importing-bookmarks-with-non-latin-characters)
- [ ] Import a large bookmark file and verify import completeness, existing entries and browser operation. [Test Case](../test_suites/tabs_bookmarks.md#importing-a-large-number-of-bookmarks)
- [ ] Import a file with nested bookmark folders and verify that the structure and URLs are preserved. [Test Case](../test_suites/tabs_bookmarks.md#importing-nested-bookmark-folders)
- [ ] Try to import a corrupted bookmark file and verify that the original entries are preserved and the browser works. [Test Case](../test_suites/tabs_bookmarks.md#importing-a-corrupted-bookmark-file)
- [ ] Delete a bookmark folder and check the contents of the other folder. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-bookmark-folder)
- [ ] Cancel editing a bookmark and check its name and URL. [Test Case](../test_suites/tabs_bookmarks.md#canceling-bookmark-editing)
- [ ] Bookmark a page and check the `Name`, `URL` and `Folder` fields on the `Edit bookmark` screen. [Test Case](../test_suites/tabs_bookmarks.md#viewing-saved-bookmark-fields-from-the-notification)
- [ ] Open a bookmark in Incognito and verify that the regular website session is not carried over. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-bookmark-in-incognito)
- [ ] Bookmark two different pages of the same website and verify that they can be edited independently. [Test Case](../test_suites/tabs_bookmarks.md#bookmarks-for-two-pages-of-the-same-website)

### Reading List

- [ ] Open a saved page from Reading list. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-page-from-reading-list)
- [ ] Change a page's status using `Mark as read`, restart the browser and check the status. Return the page to unread using `Mark as unread`. [Test Case](../test_suites/tabs_bookmarks.md#changing-and-preserving-read-status)
- [ ] Delete one page from Reading list and check the remaining entries. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-page-from-reading-list)
- [ ] Add a page using `Add to reading list` and verify that the original page remains open. [Test Case](../test_suites/tabs_bookmarks.md#adding-a-page-to-reading-list-without-following-its-link)
- [ ] Change the title of an entry in Reading list and check its address. [Test Case](../test_suites/tabs_bookmarks.md#editing-the-title-of-a-page-in-reading-list)
- [ ] Move an entry from Reading list to Mobile bookmarks and back. [Test Case](../test_suites/tabs_bookmarks.md#moving-a-page-between-reading-list-and-bookmarks)
- [ ] Find pages from regular bookmarks and Reading list using `Search your bookmarks`. [Test Case](../test_suites/tabs_bookmarks.md#finding-pages-in-bookmarks-and-reading-list)
- [ ] Change the status of multiple selected pages in Reading list. [Test Case](../test_suites/tabs_bookmarks.md#changing-the-status-of-multiple-pages-in-reading-list)
- [ ] Open a page from Reading list in a new regular tab and in Incognito. [Test Case](../test_suites/tabs_bookmarks.md#opening-a-reading-list-page-in-a-new-tab-and-in-incognito)
- [ ] Copy a link using `Copy link` from a Reading list entry's menu and check its address.
- [ ] Delete multiple selected entries from Reading list without deleting the remaining pages.

## Incognito, Site Data and Profiles

### Incognito

- [ ] Open an Incognito tab and check the appearance of the address bar and the presence of the tab in the Incognito tab list. [Test Case](../test_suites/privacy.md#opening-a-link-from-a-regular-tab-in-incognito)
- [ ] Open a link from a regular tab in a new Incognito tab. [Test Case](../test_suites/privacy.md#opening-a-link-from-a-regular-tab-in-incognito)
- [ ] Verify that the regular mode sign-in session does not carry over to Incognito. [Test Case](../test_suites/privacy.md#sign-in-isolation-between-regular-mode-and-incognito)
- [ ] Close all Incognito tabs and verify that visited pages do not appear in regular browsing history. [Test Case](../test_suites/privacy.md#closing-all-incognito-tabs)
- [ ] Close all Incognito tabs, open a new Incognito tab and verify that the sign-in session is not preserved. [Test Case](../test_suites/privacy.md#closing-all-incognito-tabs)
- [ ] Download a file in Incognito, close the Incognito tabs and open the downloaded file using Files. [Test Case](../test_suites/privacy.md#downloading-a-file-in-incognito)
- [ ] Download a file in Incognito, close the Incognito tabs and verify that the download page address does not appear in regular browsing history. [Test Case](../test_suites/privacy.md#downloading-a-file-in-incognito)
- [ ] Close one of two Incognito tabs and verify that the session is preserved in the second tab. [Test Case](../test_suites/privacy.md#sharing-a-session-between-multiple-incognito-tabs)
- [ ] Verify that `localStorage` data is not preserved between Incognito sessions. [Test Case](../test_suites/privacy.md#clearing-local-storage-after-closing-incognito)
- [ ] Bookmark a page in Incognito, close the Incognito tabs and verify that the bookmark is preserved and the visit does not appear in regular browsing history. [Test Case](../test_suites/privacy.md#adding-a-bookmark-in-incognito)
- [ ] Allow microphone access in Incognito and verify that the permission is not preserved in a new Incognito session. [Test Case](../test_suites/privacy.md#requesting-permission-again-after-closing-incognito)
- [ ] Attempt to take screenshots of a regular tab and an Incognito tab. Verify that Incognito content is not captured in the screenshot. [Test Case](../test_suites/privacy.md#taking-a-screenshot-in-incognito)
- [ ] Record the screen with an Incognito tab open and verify that the Incognito page content is hidden. [Test Case](../test_suites/privacy.md#screen-recording-in-incognito)
- [ ] Record the screen while switching between a regular tab and Incognito and verify that Incognito content is not displayed in the video. [Test Case](../test_suites/privacy.md#screen-recording-while-switching-between-regular-and-incognito-tabs)

### Site Data and Cookies

- [ ] Clear data for one website and verify that the user remains signed in on another website. [Test Case](../test_suites/privacy.md#clearing-data-for-one-site)
- [ ] Verify that an embedded resource from another website does not receive third-party cookies when they are blocked. [Test Case](../test_suites/privacy.md#blocking-third-party-cookies)
- [ ] Delete cookies and site data without deleting bookmarks. [Test Case](../test_suites/privacy.md#clearing-cookies-without-deleting-bookmarks)
- [ ] If a confirmation dialog appears when deleting site data, cancel deletion and verify that the user remains signed in. [Test Case](../test_suites/privacy.md#canceling-deletion-of-site-data)
- [ ] Clear only the cache and verify that the user remains signed in. [Test Case](../test_suites/privacy.md#sign-in-session-persistence-when-clearing-cache)
- [ ] Restart the browser and verify that `localStorage` data is preserved in regular mode. [Test Case](../test_suites/privacy.md#local-storage-persistence-after-restarting-the-browser)
- [ ] Clear data for one of two websites that support offline mode and verify that only the second website still opens offline. [Test Case](../test_suites/privacy.md#clearing-site-data-for-a-site-that-supports-offline-mode)
- [ ] Verify that `localStorage` data for two different websites is independent. [Test Case](../test_suites/privacy.md#local-storage-isolation-between-different-sites)
- [ ] Verify that sign-in on the same website is independent in two browsers and that the other browser's session is preserved when Vanadium data is cleared. [Test Case](../test_suites/privacy.md#site-data-isolation-between-browsers)
- [ ] Clear site data with the website's tab closed, open the website from a bookmark and verify that the previous sign-in session is not restored. [Test Case](../test_suites/privacy.md#deleting-site-data-when-its-tab-is-closed)

### History and Data Clearing

- [ ] Clear history for a selected time range and verify that the other entries are preserved. [Test Case](../test_suites/privacy.md#clearing-history-for-a-selected-time-range)
- [ ] Clear only history and verify that the website's microphone permission remains denied. [Test Case](../test_suites/privacy.md#site-permission-persistence-when-clearing-history)
- [ ] Delete an entry from history and open the same page through bookmarks. [Test Case](../test_suites/tabs_bookmarks.md#deleting-a-history-entry)
- [ ] Clear only browsing history and open a previously downloaded file. [Test Case](../test_suites/privacy.md#clearing-history-without-deleting-downloaded-files)

- [ ] Select only `Tabs` in `Delete browsing data` for all time and verify that previously open tabs are closed and history is preserved. [Test Case](../test_suites/privacy.md#closing-tabs-using-delete-browsing-data)

### User Profiles

- [ ] Verify that the owner profile's tabs are not displayed in the additional profile. [Test Case](../test_suites/privacy.md#tab-persistence-when-switching-android-user-profiles)
- [ ] Verify that the owner profile's bookmarks are not displayed in the additional profile. [Test Case](../test_suites/privacy.md#data-isolation-between-owner-and-additional-android-user-profiles)
- [ ] Verify that permissions for the same website are independent across user profiles. [Test Case](../test_suites/privacy.md#independent-site-permissions-in-different-android-user-profiles)
- [ ] Verify that the sign-in session from the owner profile does not carry over to the additional profile. [Test Case](../test_suites/privacy.md#data-isolation-between-owner-and-additional-android-user-profiles)
- [ ] Create a bookmark in the additional profile and verify that it does not appear in the owner profile. [Test Case](../test_suites/privacy.md#data-isolation-between-owner-and-additional-android-user-profiles)
- [ ] Block site data storage through `On-device site data` and verify that a new local website setting is not preserved when the website is reopened. [Test Case](../test_suites/privacy.md#blocking-site-data-storage)

## Site Permissions

### Camera and Microphone

- [ ] Deny a website's microphone access request and verify that the website receives no audio. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-microphone-access)
- [ ] Allow microphone access and check audio recording. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-microphone-access)
- [ ] Allow camera access and verify that the website receives the camera image. [Test Case](../test_suites/site_permissions.md#revoking-camera-permission-in-android)
- [ ] Deny the Android system microphone access request and verify that the website receives no audio. [Test Case](../test_suites/site_permissions.md#denying-microphone-access-in-the-system-dialog)
- [ ] Deny a website's camera access request and verify that the camera is not activated. [Test Case](../test_suites/site_permissions.md#denying-camera-access-at-the-site-level)
- [ ] Revoke camera permission for one website and verify that the second website's permission does not change. [Test Case](../test_suites/site_permissions.md#disabling-camera-access-for-one-of-two-sites)
- [ ] Verify that denying camera access in Android takes precedence over the site's permission. [Test Case](../test_suites/site_permissions.md#revoking-camera-permission-in-android)
- [ ] Verify that granting microphone access to one website does not grant access to another website. [Test Case](../test_suites/site_permissions.md#independent-microphone-permissions-for-different-sites)
- [ ] Select `Allow this time` for the camera and verify that the website receives the camera image. [Test Case](../test_suites/site_permissions.md#one-time-camera-access)
- [ ] Disable system camera access while the website is using the camera and verify that the camera image stops updating. [Test Case](../test_suites/site_permissions.md#disabling-the-camera-through-android-quick-settings)
- [ ] Verify that the camera and microphone can be enabled and disabled independently on the same website. [Test Case](../test_suites/site_permissions.md#separate-camera-and-microphone-permissions)
- [ ] Close a tab with an active microphone and verify that the browser no longer uses the microphone. [Test Case](../test_suites/site_permissions.md#closing-a-tab-while-the-microphone-is-in-use)
- [ ] Deny a website's camera access request and verify that Vanadium's permission in Android does not change. [Test Case](../test_suites/site_permissions.md#denying-camera-access-at-the-site-level)
- [ ] Deny microphone access in Android settings after granting permission to the website and verify that the website receives no audio. [Test Case](../test_suites/site_permissions.md#revoking-microphone-permission-in-android)

### Location

- [ ] Allow location access and verify that the website receives the location. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-location-access-in-android)
- [ ] Select `Never allow` in the site prompt and verify that the website does not receive the location. [Test Case](../test_suites/site_permissions.md#allowing-location-access-after-denial)
- [ ] Reset site permissions and verify that the location access prompt appears again. [Test Case](../test_suites/site_permissions.md#allowing-location-access-after-denial)
- [ ] Revoke location permission in Android settings and verify that the website does not receive coordinates when location is requested again. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-location-access-in-android)
- [ ] Select `Precise` and verify that the website receives precise location. [Test Case](../test_suites/site_permissions.md#precise-location-access)
- [ ] Select `Approximate` and verify that the website does not receive precise location. [Test Case](../test_suites/site_permissions.md#approximate-location-access)
- [ ] Select `Allow while visiting the site` and request location again while visiting the website. [Test Case](../test_suites/site_permissions.md#location-access-while-visiting-the-site)
- [ ] Select `Allow this time` and verify that the website receives the location. [Test Case](../test_suites/site_permissions.md#one-time-location-access)
- [ ] Deny the Android system location access request after allowing access at the site level and verify that the website does not receive the location. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-location-access-in-android)

### Notifications

- [ ] Allow website notifications and receive a test notification. [Test Case](../test_suites/site_permissions.md#disabling-notifications-for-one-of-two-sites)
- [ ] Revoke a website's notification permission and verify that no new notifications are received. [Test Case](../test_suites/site_permissions.md#disabling-notifications-for-one-of-two-sites)
- [ ] Disable Vanadium notifications in Android and verify that a notification from an allowed website is not received. [Test Case](../test_suites/site_permissions.md#disabling-and-re-enabling-notifications-in-android)
- [ ] Block notifications for one website and verify that notifications are received from another website. [Test Case](../test_suites/site_permissions.md#disabling-notifications-for-one-of-two-sites)
- [ ] Disable and re-enable Vanadium notifications in Android and verify that individual site permissions are preserved. [Test Case](../test_suites/site_permissions.md#disabling-and-re-enabling-notifications-in-android)

### Other Site Permissions

- [ ] Check pop-up blocking and add an exception for one website. [Test Case](../test_suites/site_permissions.md#allowing-pop-ups-for-a-specific-site)
- [ ] Disable sound on one website and check sound playback on another website. [Test Case](../test_suites/site_permissions.md#disabling-sound-for-a-specific-site)
- [ ] Block JavaScript for one website and check JavaScript functionality on another website. [Test Case](../test_suites/site_permissions.md#disabling-javascript-for-a-specific-site)
- [ ] Check the current site's settings through `Site controls` and locate it in `All sites` without confusing it with other websites. [Test Case](../test_suites/site_permissions.md#viewing-site-permissions)
- [ ] Select `Allow this time` for the microphone and verify that audio is received. [Test Case](../test_suites/site_permissions.md#allowing-and-denying-microphone-access)
- [ ] Dismiss the combined camera and microphone prompt without granting permission, repeat the request, allow access and check the camera image and audio. [Test Case](../test_suites/site_permissions.md#requesting-camera-and-microphone-access-simultaneously)
- [ ] Disable `Camera` in site permissions while the camera is in use and verify that the website receives no new frames. [Test Case](../test_suites/site_permissions.md#disabling-camera-access-while-in-use)
- [ ] Disable `Microphone` in site permissions while the microphone is in use and verify that the website receives no audio. [Test Case](../test_suites/site_permissions.md#disabling-microphone-access-while-in-use)
- [ ] After revoking camera and microphone permissions, play a previously recorded video and verify that the camera and microphone are not activated. [Test Case](../test_suites/site_permissions.md#playing-video-after-disabling-camera-and-microphone-access)
- [ ] Close a tab with an active camera and verify that the camera is no longer in use. [Test Case](../test_suites/site_permissions.md#closing-a-tab-while-the-camera-is-in-use)
- [ ] Disable and re-enable location in Android and check whether the website works. [Test Case](../test_suites/site_permissions.md#disabling-location-in-android)
- [ ] Reset permissions for one website and verify that the prompt appears again and the other website's permissions are preserved. [Test Case](../test_suites/site_permissions.md#resetting-permissions-for-a-specific-site)
- [ ] Check setting a global block and allowing requests again for `Camera`, `Microphone`, `Location` and `Notifications` through `Site settings`. [Test Case](../test_suites/site_permissions.md#changing-global-site-permissions)
- [ ] Change `Automatically remove permissions` and verify that the setting is preserved after restarting. [Test Case](../test_suites/site_permissions.md#automatically-remove-permissions-setting-persistence)

## Vanadium Controls

### JavaScript, JIT and WebAssembly

- [ ] Verify that `JavaScript JIT` is disabled by default. [Test Case](../test_suites/vanadium_controls.md#javascript-functionality-with-jit-disabled)
- [ ] Check JavaScript functionality with JIT disabled. [Test Case](../test_suites/vanadium_controls.md#javascript-functionality-with-jit-disabled)
- [ ] Allow JIT for one website and verify that the other website's setting does not change. [Test Case](../test_suites/vanadium_controls.md#enabling-javascript-jit-for-a-specific-site)
- [ ] Restart the browser and verify that the JIT permission is preserved. [Test Case](../test_suites/vanadium_controls.md#enabling-javascript-jit-for-a-specific-site)
- [ ] Reset site permissions and verify that JavaScript JIT returns to the default setting. [Test Case](../test_suites/vanadium_controls.md#resetting-the-javascript-jit-permission-for-a-specific-site)
- [ ] Revoke JIT permission for a website and check the setting in a previously opened tab and a new tab after the page loads. [Test Case](../test_suites/vanadium_controls.md#disabling-javascript-jit-with-multiple-tabs-of-the-same-site-open)
- [ ] Verify that granting JIT permission does not override the JavaScript block. [Test Case](../test_suites/vanadium_controls.md#blocking-javascript-while-jit-is-enabled)

### Content Filtering

- [ ] Verify that resources are blocked when filtering is enabled and that regular resources load. [Test Case](../test_suites/vanadium_controls.md#disabling-ad-blocking-for-a-specific-site)
- [ ] Disable filtering for one website and verify that filtering continues to work on another website. [Test Case](../test_suites/vanadium_controls.md#disabling-ad-blocking-for-a-specific-site)
- [ ] Reset site permissions, restart the browser and verify that ad blocking is enabled again. [Test Case](../test_suites/vanadium_controls.md#resetting-the-ads-permission-for-a-site)
- [ ] Check filtering functionality in regular mode and Incognito with the same settings. [Test Case](../test_suites/vanadium_controls.md#ad-blocking-in-regular-mode-and-incognito)
- [ ] Disable filtering for two websites, enable it for one website and verify that both settings are preserved after restarting the browser. [Test Case](../test_suites/vanadium_controls.md#ad-blocking-setting-persistence-across-different-sites)
- [ ] Change the browser language and verify that the filtering exception is preserved without affecting another website's setting. [Test Case](../test_suites/vanadium_controls.md#ad-blocking-setting-persistence-after-changing-the-browser-language)
- [ ] Check content filtering after reloading the page in a new tab. [Test Case](../test_suites/vanadium_controls.md#ad-blocking-after-opening-a-site-in-a-new-tab)

### Autofill and Passkeys

- [ ] Cancel system autofill and verify that the fields remain empty. [Test Case](../test_suites/vanadium_controls.md#canceling-and-confirming-autofill)
- [ ] Confirm autofill and check that the populated credentials match the selected account. [Test Case](../test_suites/vanadium_controls.md#selecting-an-account-for-autofill)
- [ ] Cancel passkey sign-in and verify that the user is not signed in. Repeat sign-in and confirm it. [Test Case](../test_suites/vanadium_controls.md#signing-in-with-a-passkey)
- [ ] Select another account from the autofill list and check the populated credentials. [Test Case](../test_suites/vanadium_controls.md#selecting-an-account-for-autofill)
- [ ] Trigger system autofill, switch to another application, return and verify that the data is filled in only in the intended form. [Test Case](../test_suites/vanadium_controls.md#autofill-after-switching-between-applications)

### WebRTC, Sensors and Protected Content

- [ ] Change the WebRTC policy and verify that the setting is preserved after restarting the browser. [Test Case](../test_suites/vanadium_controls.md#webrtc-setting-persistence)
- [ ] Check the initial Motion sensors state and change the website's permission. [Test Case](../test_suites/vanadium_controls.md#configuring-motion-sensor-access)
- [ ] While protected content is blocked, navigate to another page, return and play a regular video again. [Test Case](../test_suites/vanadium_controls.md#playing-regular-video-with-protected-content-blocked)
- [ ] Change the global `Ads` setting and check ad blocking on a website without a site-specific exception. [Test Case](../test_suites/vanadium_controls.md#changing-the-global-ads-setting)

## Android Integration

### External Links

- [ ] Set Vanadium as the default browser and open an HTTPS link from another app. [Test Case](../test_suites/android_integration.md#opening-a-link-with-the-default-browser)
- [ ] Open an external link with `Open external links in incognito` enabled and check the tab mode. [Test Case](../test_suites/android_integration.md#external-links-from-two-apps-while-a-regular-session-is-open)
- [ ] Change the default browser from Vanadium to another browser and back, verifying that a link from Messaging opens in the selected browser each time. [Test Case](../test_suites/android_integration.md#changing-the-default-browser)
- [ ] Verify that an Android App Link opens with the association to the app enabled and disabled. [Test Case](../test_suites/android_integration.md#opening-a-verified-android-app-link)
- [ ] Open links from two apps in Incognito and verify that the regular tab remains open. [Test Case](../test_suites/android_integration.md#external-links-from-two-apps-while-a-regular-session-is-open)
- [ ] Disable `Open external links in incognito`, reopen an external link in a regular tab and verify that the previously opened Incognito tab is preserved. [Test Case](../test_suites/android_integration.md#reopening-an-external-link-after-disabling-external-incognito)

### Messaging

- [ ] Open an SMS link and check the page URL. [Test Case](../test_suites/android_integration.md#opening-a-link-from-an-sms-in-messaging)
- [ ] Open an MMS link and check the page content. [Test Case](../test_suites/android_integration.md#opening-a-link-from-an-mms-in-messaging)
- [ ] Return from Vanadium to the original conversation in Messaging. [Test Case](../test_suites/android_integration.md#opening-a-link-from-an-sms-in-messaging)
- [ ] Open a link with query parameters and a fragment from Messaging and check the full URL. [Test Case](../test_suites/android_integration.md#opening-a-link-from-an-mms-in-messaging)
- [ ] Share a link from Vanadium to Messaging through `Share` and verify the URL in the message field. [Test Case](../test_suites/android_integration.md#sharing-a-link-from-vanadium-to-messaging)
- [ ] Return from Messaging to the original Vanadium page without sending the message. [Test Case](../test_suites/android_integration.md#sharing-a-link-from-vanadium-to-messaging)

### Custom Tabs

- [ ] Open a Custom Tab, check the `Running in Vanadium` label and return to the original app. [Test Case](../test_suites/android_integration.md#custom-tab-and-returning-to-the-app)
- [ ] Open the page from the Custom Tab in the full Vanadium app and check the URL. [Test Case](../test_suites/android_integration.md#opening-a-custom-tab-in-the-full-browser)
- [ ] Open two Custom Tabs from different apps and verify that each returns to the corresponding app. [Test Case](../test_suites/android_integration.md#returning-from-each-of-two-custom-tabs)
- [ ] Sign in to a website in the regular browser and verify that the sign-in state is preserved when opening the same site in a regular Custom Tab. [Test Case](../test_suites/android_integration.md#regular-session-when-opening-a-site-in-a-custom-tab)
- [ ] Follow a link within a Custom Tab, share the URL of the open page and verify that closing the tab returns to the original app. [Test Case](../test_suites/android_integration.md#sharing-the-current-url-after-navigating-within-a-custom-tab)
- [ ] Copy the final URL after a redirect using `Copy Link`. [Test Case](../test_suites/android_integration.md#copying-the-final-url-from-a-vanadium-custom-tab)
- [ ] Cancel `Share` in a Custom Tab and verify that the page remains open. [Test Case](../test_suites/android_integration.md#canceling-link-sharing-from-a-custom-tab)

### Share and Android Intents

- [ ] Cancel URL sharing through `Share` and verify that the current page is unchanged. [Test Case](../test_suites/android_integration.md#sharing-a-url-from-the-share-menu)
- [ ] Share a URL through `Share` and verify the full URL in the receiving app. [Test Case](../test_suites/android_integration.md#sharing-a-url-from-the-share-menu)
- [ ] Share a URL from another app to Vanadium through `Share` if Vanadium is available in the app list. [Test Case](../test_suites/android_integration.md#opening-a-link-from-the-android-share-menu)
- [ ] Share a link from another browser to Vanadium through Share and check the URL. [Test Case](../test_suites/android_integration.md#sharing-a-link-from-another-browser-to-vanadium)
- [ ] Open the current page in Incognito in the same browser using `Share` and verify that the original tab is preserved. [Test Case](../test_suites/android_integration.md#opening-the-current-page-in-incognito-using-share)
- [ ] Open a page from a regular Vanadium tab in another browser using `Share` and check the URL. [Test Case](../test_suites/android_integration.md#opening-a-page-in-another-browser-using-share)
- [ ] Open a page from an Incognito tab in another browser using `Share` and check the URL. [Test Case](../test_suites/android_integration.md#opening-a-page-in-another-browser-using-share)
- [ ] Share selected text and verify that the text is shared rather than the page URL. [Test Case](../test_suites/android_integration.md#sharing-selected-text-instead-of-the-page-url)
- [ ] Open a phone number link and check the number without making a call. [Test Case](../test_suites/android_integration.md#opening-a-phone-number-from-a-page-without-calling)
- [ ] Open an email link and check the recipient address without sending the email. [Test Case](../test_suites/android_integration.md#opening-an-email-link-without-sending-an-email)

### System Camera

- [ ] Take a photo using the system camera from a website and check the attached photo without uploading it. [Test Case](../test_suites/android_integration.md#attaching-a-photo-from-the-system-camera-on-a-website)
- [ ] Cancel attaching a photo using the system camera and verify that the original page remains open and no photo is attached. [Test Case](../test_suites/android_integration.md#canceling-a-photo-attachment-from-the-system-camera)

## Files and Media

### Downloads

- [ ] Download a file, open it using `Open` in the `File downloaded` message, then open it from `Downloads`. [Test Case](../test_suites/files_media.md#downloading-and-opening-a-file)
- [ ] Cancel a file download before completion, download the same file again and open it. [Test Case](../test_suites/files_media.md#canceling-and-restarting-a-file-download)
- [ ] Pause a download, verify that it stops progressing, resume it and open the downloaded file. [Test Case](../test_suites/files_media.md#pausing-and-resuming-a-file-download)
- [ ] Download the same file again through `Download file again?` and verify that both files are saved with different names and open. [Test Case](../test_suites/files_media.md#downloading-the-same-file-again)
- [ ] Cancel a repeated download using `Cancel` and verify that the previously downloaded file opens. [Test Case](../test_suites/files_media.md#canceling-a-repeated-file-download)
- [ ] Start downloading two files simultaneously and open both files after completion. [Test Case](../test_suites/files_media.md#downloading-multiple-files-simultaneously)
- [ ] Cancel one of two active downloads and verify that the second file downloads and opens. [Test Case](../test_suites/files_media.md#canceling-one-of-two-downloads)
- [ ] Send Vanadium to the background during a download, return and open the file after completion. [Test Case](../test_suites/files_media.md#downloading-a-file-with-the-browser-in-the-background)
- [ ] When downloading, enter a file name with non-Latin characters, for example `фотография.jpg`, and verify its name and that the file opens. [Test Case](../test_suites/files_media.md#saving-a-file-with-non-latin-characters-in-its-name)
- [ ] Tap a downloaded file with no compatible app, verify that its entry remains in Downloads and open another file. [Test Case](../test_suites/files_media.md#opening-a-file-without-a-compatible-app)

### Download Settings and File Management

- [ ] With `Ask where to save files` enabled, cancel a download in the `Choose where to download` dialog, retry the download and verify that the file is saved with the specified name. [Test Case](../test_suites/files_media.md#confirming-and-canceling-a-download-in-the-save-location-dialog)
- [ ] Disable and enable `Ask where to save files` and verify that the `Choose where to download` dialog is absent and displayed accordingly. [Test Case](../test_suites/files_media.md#downloading-without-a-save-location-prompt)
- [ ] Select `Don't show again` when downloading and verify that the save location dialog does not appear on the next download. [Test Case](../test_suites/files_media.md#downloading-without-a-save-location-prompt)
- [ ] Apply each filter in Downloads and verify that matching file types are displayed. Return to the full download list. [Test Case](../test_suites/files_media.md#filters-in-downloads)
- [ ] Find a file in Downloads by part of its name, open it and clear the search query. [Test Case](../test_suites/files_media.md#searching-downloaded-files)
- [ ] Delete a downloaded file through Files and verify that it is no longer present in Downloads. [Test Case](../test_suites/files_media.md#deleting-a-downloaded-file-through-files)
- [ ] Delete a downloaded file through Downloads and verify that it is absent from Files and the other files are preserved. [Test Case](../test_suites/files_media.md#deleting-a-downloaded-file-through-downloads)
- [ ] Download a file using `Download link` in the link context menu and open it. [Test Case](../test_suites/files_media.md#downloading-a-file-with-download-link)
- [ ] Change the `Automatic downloads` setting in Site settings, reopen the setting and verify that each selected state is preserved. [Test Case](../test_suites/files_media.md#automatic-downloads-setting)

### Offline Pages

- [ ] Download a web page from the Vanadium menu, disconnect from the internet, open it from Downloads and check the `Offline` label and information about the saved copy. [Test Case](../test_suites/files_media.md#opening-a-saved-page-offline)
- [ ] With an offline copy open, restore the internet connection, tap `Reload` and verify that the online version of the same page opens. [Test Case](../test_suites/files_media.md#switching-from-a-saved-page-to-its-online-version)
- [ ] Delete a saved web page from Downloads and verify that other downloaded files remain accessible. [Test Case](../test_suites/files_media.md#deleting-a-saved-page)

### File Upload

- [ ] Open the file picker on a website, cancel selection and verify that no file is attached. [Test Case](../test_suites/files_media.md#selecting-a-file-to-upload-to-a-website)
- [ ] Select and upload a file with spaces in its name, then check the selected file and its name. [Test Case](../test_suites/files_media.md#selecting-a-file-to-upload-to-a-website)
- [ ] Attach a file, reopen the file picker, cancel selection and verify that the previously attached file is unchanged. [Test Case](../test_suites/files_media.md#canceling-a-change-to-the-selected-file)
- [ ] Select and upload one of two images with the same name from different folders and verify that the selected image is displayed. [Test Case](../test_suites/files_media.md#selecting-a-file-with-the-same-name-in-different-folders)
- [ ] Select multiple files, upload them to a website and verify that all selected files are displayed. [Test Case](../test_suites/files_media.md#uploading-multiple-files-to-a-website)

### PDF

- [ ] Disable `Automatically open PDFs`, download a PDF, verify that it does not open automatically, then open the document using `Open` and from Downloads. Return to the original page. [Test Case](../test_suites/files_media.md#manually-opening-a-downloaded-pdf)
- [ ] Enable `Automatically open PDFs`, download a PDF and verify that the intended document opens automatically in PDF Viewer and remains in Downloads after returning. [Test Case](../test_suites/files_media.md#automatically-opening-a-pdf)

### Images

- [ ] Open an image using `Open image in new tab` and verify the selected image and that the original tab is preserved. [Test Case](../test_suites/files_media.md#opening-an-image-in-a-new-tab)
- [ ] Open and close `Preview image`, verify the image and that no new tab was created. [Test Case](../test_suites/files_media.md#previewing-an-image)
- [ ] Open an image in a new tab from the preview and check its content. [Test Case](../test_suites/files_media.md#previewing-an-image)
- [ ] Copy an image using `Copy image`, paste it into another app and verify that the image, not a link, is pasted. [Test Case](../test_suites/files_media.md#copying-an-image)
- [ ] Download an image using `Download image` and open it from Downloads. [Test Case](../test_suites/files_media.md#downloading-an-image)
- [ ] Download an animated GIF using `Download image` and verify animation playback in a compatible app. [Test Case](../test_suites/files_media.md#downloading-an-image)
- [ ] Select `Share image`, check the image and link in the `Sharing image` menu, close the menu and return to the original page. [Test Case](../test_suites/files_media.md#sharing-an-image)
- [ ] Select an app using `Share image` and check the shared image and link if the app supports receiving the link. [Test Case](../test_suites/files_media.md#sharing-an-image)

### Video

- [ ] Play a video on a website, pause it and resume playback. [Test Case](../test_suites/files_media.md#video-controls-and-full-screen-mode)
- [ ] Seek through a video, enter and exit full-screen mode, and verify that playback does not restart. [Test Case](../test_suites/files_media.md#video-controls-and-full-screen-mode)
- [ ] Mute and unmute the audio in the web player and verify that video playback continues. [Test Case](../test_suites/files_media.md#muting-and-unmuting-video)
- [ ] Record a video with audio on a website, play it, download it and verify the video and audio in the downloaded file. [Test Case](../test_suites/files_media.md#recording-and-downloading-a-video-on-a-website)

## Network and Errors

### Network Connection

- [ ] Disconnect from the internet, open a previously unvisited page and check the error message. [Test Case](../test_suites/network_errors.md#opening-a-page-offline-and-restoring-the-connection)
- [ ] Restore the internet connection, reload the page and verify that it opens. [Test Case](../test_suites/network_errors.md#opening-a-page-offline-and-restoring-the-connection)
- [ ] Switch from Wi-Fi to mobile data and open a new page. [Test Case](../test_suites/network_errors.md#switching-between-wi-fi-and-mobile-data)
- [ ] Reconnect to Wi-Fi and verify that a new page opens. [Test Case](../test_suites/network_errors.md#switching-between-wi-fi-and-mobile-data)
- [ ] Disconnect from the internet during a download and verify that the incomplete download is not shown as successful. [Test Case](../test_suites/network_errors.md#loss-of-internet-connection-during-a-download)
- [ ] Restore the internet connection, resume or restart the download if needed and open the file. [Test Case](../test_suites/network_errors.md#loss-of-internet-connection-during-a-download)
- [ ] Switch from Wi-Fi to mobile data during a download, check the download status and open the file after the download finishes. [Test Case](../test_suites/network_errors.md#switching-networks-during-a-download)
- [ ] Open a new page after disconnecting from a VPN if connections without the VPN are allowed. [Test Case](../test_suites/network_errors.md#opening-pages-after-disconnecting-from-a-vpn)

### Network Permission

- [ ] Revoke the `Network` permission for Vanadium in Android settings, open a previously unvisited page, restore the permission and reload the page. [Test Case](../test_suites/network_errors.md#revoking-and-restoring-the-network-permission)

### Network and Server Errors

- [ ] Open a nonexistent address, correct it to a working one and verify that the website opens. [Test Case](../test_suites/network_errors.md#correcting-an-invalid-website-address)
- [ ] Open a page with a 404 error, then open a working page on the same website. [Test Case](../test_suites/network_errors.md#opening-a-nonexistent-page-on-a-website)
- [ ] Open a nonexistent address in a new tab and verify that the website in the first tab works. [Test Case](../test_suites/network_errors.md#using-another-tab-when-a-page-fails-to-load)

### Certificate Errors

- [ ] Open an HTTPS website with an invalid certificate and check the warning without proceeding past it. [Test Case](../test_suites/network_errors.md#opening-a-website-with-an-invalid-certificate)
- [ ] Return to the previous working page after the certificate warning. [Test Case](../test_suites/network_errors.md#opening-a-website-with-an-invalid-certificate)
- [ ] With a certificate warning displayed, open a working HTTPS website in a new tab and verify that the warning remains in the first tab. [Test Case](../test_suites/network_errors.md#using-another-tab-during-a-certificate-error)

## Vanadium WebView

- [ ] Verify that `Vanadium System WebView` is selected in `WebView implementation`. [Test Case](../test_suites/webview.md#selecting-vanadium-system-webview-and-navigating)
- [ ] Open a web page within a WebView app, follow an internal link and go back. [Test Case](../test_suites/webview.md#selecting-vanadium-system-webview-and-navigating)
- [ ] With `Open external links in incognito` disabled, open a page from a WebView app in a regular Vanadium tab. [Test Case](../test_suites/webview.md#opening-a-page-from-webview-in-a-regular-tab-and-incognito)
- [ ] With the setting enabled, reopen the page in the browser and find it in the Incognito tab list. [Test Case](../test_suites/webview.md#opening-a-page-from-webview-in-a-regular-tab-and-incognito)
- [ ] Return from Vanadium to the app and verify that the original page is accessible. [Test Case](../test_suites/webview.md#opening-a-page-from-webview-in-a-regular-tab-and-incognito)
- [ ] Send the app with an open WebView to the background, return and check navigation within WebView. [Test Case](../test_suites/webview.md#returning-to-an-app-with-an-open-webview)
- [ ] Disconnect from the internet, open a new page within WebView, restore the connection and try opening the page again. [Test Case](../test_suites/webview.md#restoring-internet-connectivity-in-webview)

## Accessibility and Localization

- [ ] Find the address bar with TalkBack, enter a URL and open a website. [Test Case](../test_suites/accessibility_localization.md#opening-a-page-with-talkback)
- [ ] Find a link on a page with TalkBack and double-tap it to open it. [Test Case](../test_suites/accessibility_localization.md#opening-a-page-with-talkback)
- [ ] Switch between tabs with TalkBack and close one tab. [Test Case](../test_suites/accessibility_localization.md#managing-tabs-with-talkback)
- [ ] Use TalkBack to read a microphone permission prompt and deny access. [Test Case](../test_suites/accessibility_localization.md#permission-prompt-with-talkback)
- [ ] Increase the system font size and check the menu, tabs and site settings. [Test Case](../test_suites/accessibility_localization.md#increasing-the-system-font-size)
- [ ] Rotate the device while entering text and check the contents of the field. [Test Case](../test_suites/accessibility_localization.md#rotating-the-device-while-entering-text)
- [ ] Copy text containing characters from different languages and emoji, paste it into another app and compare the result. [Test Case](../test_suites/accessibility_localization.md#displaying-and-copying-text-with-different-characters)
- [ ] Change the interface language and check the menu, site settings and the Delete browsing data dialog. [Test Case](../test_suites/accessibility_localization.md#changing-the-interface-language)
- [ ] Find and open the desired bookmark with TalkBack. [Test Case](../test_suites/accessibility_localization.md#opening-bookmarks-with-talkback)
- [ ] Open a link in a Custom Tab with TalkBack, follow a link on the page and close the tab. [Test Case](../test_suites/accessibility_localization.md#using-a-custom-tab-with-talkback-enabled)
- [ ] Increase the system display size, request microphone access and verify that the prompt can be answered. [Test Case](../test_suites/accessibility_localization.md#permission-prompt-with-increased-display-size)
- [ ] Cancel data deletion with increased font size and check History. [Test Case](../test_suites/accessibility_localization.md#canceling-data-deletion-with-increased-font-size)
- [ ] With increased font size, switch between regular and Incognito tabs and close only the Incognito tab. [Test Case](../test_suites/accessibility_localization.md#managing-regular-and-incognito-tabs-with-increased-font-size)
- [ ] Rotate the device while a permission prompt is open and verify that permission is not granted automatically. [Test Case](../test_suites/accessibility_localization.md#rotating-the-screen-while-a-permission-prompt-is-open)
- [ ] Change the interface language and open a saved bookmark. [Test Case](../test_suites/accessibility_localization.md#bookmark-preservation-when-changing-the-language)
- [ ] Switch between regular and Incognito tabs with TalkBack. [Test Case](../test_suites/accessibility_localization.md#switching-between-regular-and-incognito-tabs-with-talkback)
- [ ] Dismiss the keyboard using the Android Back action, check the entered text and return to the previous page. [Test Case](../test_suites/accessibility_localization.md#dismissing-the-keyboard-while-filling-in-a-field)
- [ ] Change Default zoom and check Preview and the zoom of a site without a saved exception. [Test Case](../test_suites/accessibility_localization.md#changing-the-default-page-zoom)
- [ ] Verify that the zoom option appears and disappears in the menu when changing Show zoom option in main menu. [Test Case](../test_suites/accessibility_localization.md#showing-the-zoom-option-in-the-menu)
- [ ] Remove the saved zoom for one site and check the zoom of both sites. [Test Case](../test_suites/accessibility_localization.md#saving-and-resetting-per-site-zoom)
- [ ] Check the bottom address bar and menu with increased font size. [Test Case](../test_suites/accessibility_localization.md#bottom-address-bar-with-increased-font-size)
- [ ] Close the menu and verify that the menu button is accessible with TalkBack. [Test Case](../test_suites/accessibility_localization.md#talkback-focus-after-closing-the-menu)
- [ ] Cancel file selection with TalkBack, select a file again and verify that its name is accessible. [Test Case](../test_suites/accessibility_localization.md#selecting-a-file-with-talkback-after-cancellation)

## Updates and Recovery

### Application Recovery

- [ ] Reboot the device, verify that the bookmark is preserved and open the downloaded file without internet access. [Test Case](../test_suites/updates_recovery.md#preserving-data-after-a-device-reboot)
- [ ] Send the browser to the background, switch internet connections and return to the open page. [Test Case](../test_suites/updates_recovery.md#returning-to-vanadium-after-switching-networks)
- [ ] Force stop Vanadium, reopen the app, open the bookmark and a new page. [Test Case](../test_suites/updates_recovery.md#relaunching-vanadium-after-a-force-stop)
- [ ] Force stop the WebView app, reopen the page and follow a link. [Test Case](../test_suites/updates_recovery.md#webview-after-a-force-stop-of-the-app)
- [ ] Lock and unlock the device, return to the browser and follow a link. [Test Case](../test_suites/updates_recovery.md#returning-to-vanadium-after-locking-the-device)

## Additional Configurations

When the relevant device feature is available.

- [ ] Resize the Vanadium window in split-screen mode and check the address bar, tabs, menu and exit from split-screen mode. [Test Case](../test_suites/additional_configurations.md#using-vanadium-in-split-screen-mode)
- [ ] Open a link using Open in new window and verify independent navigation in both windows. [Test Case](../test_suites/additional_configurations.md#opening-a-link-in-another-vanadium-window)
- [ ] Move a tab using Move to other window and check the tab lists in both windows. [Test Case](../test_suites/additional_configurations.md#moving-a-tab-between-vanadium-windows)

## Shortcuts and Web Apps

Run web app checks on websites that support installation.

- [ ] Add a website shortcut to the home screen and open the website using the shortcut. [Test Case](../test_suites/web_apps.md#adding-a-website-shortcut-to-the-home-screen)
- [ ] Cancel shortcut creation and verify that it does not appear on the home screen. [Test Case](../test_suites/web_apps.md#canceling-website-shortcut-creation)
- [ ] Remove the website shortcut and verify that the website opens from Bookmarks. [Test Case](../test_suites/web_apps.md#removing-a-website-shortcut-from-the-home-screen)
- [ ] Install a web app and launch it from the home screen or app list. [Test Case](../test_suites/web_apps.md#installing-and-launching-a-web-app)
- [ ] Uninstall a web app and open its separately saved website bookmark. [Test Case](../test_suites/web_apps.md#uninstalling-a-web-app-without-deleting-its-bookmark)

## Browser Settings

### Appearance

- [ ] Switch the address bar position between `Top` and `Bottom` and verify address entry in both positions. [Test Case](../test_suites/browser_settings.md#changing-the-address-bar-position)
- [ ] Change the address bar position and restart the browser to verify that the setting is preserved. [Test Case](../test_suites/browser_settings.md#changing-the-address-bar-position)
- [ ] Change the address bar position by long-pressing and verify the value in `Settings` → `Address bar`. [Test Case](../test_suites/browser_settings.md#changing-the-address-bar-position-by-long-pressing)
- [ ] Switch between the `Light` and `Dark` themes in `Appearance` → `Theme` and verify the UI appearance. [Test Case](../test_suites/browser_settings.md#changing-the-browser-theme)
- [ ] Select `System default` in Vanadium and verify that it switches between light and dark themes when the Android theme changes. [Test Case](../test_suites/browser_settings.md#following-the-android-system-theme)
- [ ] Select `Share this page` and `New tab` in `Toolbar shortcut` and verify the button action. [Test Case](../test_suites/browser_settings.md#changing-the-toolbar-shortcut-action)
- [ ] Disable and enable `Toolbar shortcut`, checking the button visibility and functionality. [Test Case](../test_suites/browser_settings.md#enabling-and-disabling-toolbar-shortcut)

### Homepage and New Tab Page

- [ ] Set a custom homepage, open it using Home, and restore the default Vanadium homepage. [Test Case](../test_suites/browser_settings.md#changing-the-homepage)
- [ ] Disable and enable `Homepage`, checking whether homepage selection is available and the Home button is visible. [Test Case](../test_suites/browser_settings.md#enabling-and-disabling-the-home-button)
- [ ] Disable `My shortcuts`, enable it again and open a previously displayed shortcut. [Test Case](../test_suites/browser_settings.md#displaying-site-shortcuts-on-the-new-tab-page)
- [ ] Verify whether settings for individual cards are available with the `New tab page cards` toggle on and off. [Test Case](../test_suites/browser_settings.md#managing-new-tab-page-cards)

### General Settings

- [ ] Find `Address bar` using `Search settings` and open the result. [Test Case](../test_suites/browser_settings.md#searching-settings)
- [ ] Search for `ad` in `Search settings`, select `Ads` and verify that `Site settings` opens with `Ads` highlighted. [Test Case](../test_suites/browser_settings.md#searching-settings)
- [ ] Search settings with a query that has no matches. [Test Case](../test_suites/browser_settings.md#searching-settings)
- [ ] Open Android notification settings using `Settings` → `Notifications` and return to the browser. [Test Case](../test_suites/browser_settings.md#opening-system-notification-settings)
- [ ] Enable `Close tabs on exit`, open regular tabs, close and relaunch the browser. Verify that the previous tabs are not restored. [Test Case](../test_suites/browser_settings.md#closing-tabs-with-close-tabs-on-exit-enabled)
- [ ] Change the interval in `Move to inactive section`, then select `Never` and verify that each selected value is preserved. [Test Case](../test_suites/browser_settings.md#changing-the-interval-for-moving-tabs-to-inactive)
- [ ] Change `Archive duplicate tabs` and `Automatically close inactive items` and verify that the settings are preserved when the section is reopened. [Test Case](../test_suites/browser_settings.md#preserving-inactive-tab-settings)
