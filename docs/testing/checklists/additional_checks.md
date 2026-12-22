# Vanadium - Additional Checks

Run these checks when the required conditions are available, based on the changes and regression risk. They are not part of the mandatory quick Smoke or Regression. If the necessary conditions are unavailable, skip the check and record why. If a check is required for a particular change, include it in the current test run.

Restore changed settings after testing. When clearing data, filling storage or working with accounts, use data and environments that can be safely modified.

Applications and websites: [Test Data](../test_data.md).

## Launch and Navigation

- [ ] Reload a page after changing its content on the server and verify that the new content is displayed. [Test Case](../test_suites/launch_navigation.md#reloading-a-page-after-its-content-changes)

## Site Permissions and Vanadium Controls

- [ ] **Automatic downloads behavior.** Preconditions: A site that starts multiple automatic downloads is available (Permission.site → Auto Download). Check: Compare allowing and blocking automatic downloads. When blocked, subsequent automatic downloads are prevented; when allowed, the site can start them. Check the first user-initiated download separately.
- [ ] **Send a “Do Not Track” request.** On HTTPBingo Headers, compare the headers with the setting enabled and disabled. When enabled, the browser sends DNT: 1; when disabled, it does not send the Do Not Track request. Restore the setting.
- [ ] **Editing a local file.** Preconditions: A site can open and edit a local file; use a copy of the file. Check: Compare allowing and denying File editing. When denied, the file is not modified; when allowed, the site can save the change.
- [ ] **Passkey isolation between two sites.** Preconditions: Two independent sites support passkey sign-in and a credential provider is configured. Check: Create a passkey on the first site, verify sign-in there and request sign-in on the second site. The first site's passkey is not offered on the second site.
- [ ] **Switching autofill providers.** Preconditions: Two autofill providers with different credentials are configured. Check: Switch the Android provider and repeat autofill on an empty form. Credentials from the selected provider are used.
- [ ] **Motion sensors behavior.** Preconditions: A site displays readings from supported sensors. Check: Compare access to Motion sensors data when allowed and denied; after denial, the site receives no new readings.
- [ ] **Recording contents after revoking camera and microphone permissions.** Preconditions: A site supports recording and downloading video with sound, and both features have been confirmed to work. Check: Compare the file recorded before revocation with the result after revocation. The site receives no new frames or audio; the previously saved recording may remain available.

## Browser Settings

- [ ] **Adding a bookmark using Toolbar shortcut.** Preconditions: `Add to bookmarks` is available; a page that is not bookmarked is open. Check: Select this action, tap the button on the browser toolbar, open `Bookmarks` and open the added bookmark. The page is bookmarked and opens.
- [ ] **Automatic Toolbar shortcut selection.** Select `Based on your usage`, compare `Current recommendation` with the displayed button and verify its action. It is not necessary to make the recommendation change.
- [ ] **Search suggestions.** Preconditions: Search engine suggestions can be distinguished from local suggestions. Check: Compare entering a query with `Improve search suggestions` enabled and disabled. When disabled, search engine suggestions are not displayed and search still works. Local suggestions may remain. If the source of suggestions cannot be identified, clarify the behavior in Investigation first.
- [ ] **Safe Browsing settings.** Select another available protection option in `Settings` → `Privacy and security` → `Safe Browsing`, leave the section and reopen it. The selected option is preserved. Restore the original setting.
- [ ] **Warning when opening an HTTP website.** Preconditions: A public website is available over HTTP without an automatic redirect to HTTPS. Check: Compare opening its HTTP address with warnings for insecure public sites enabled in `Always use secure connections` and with the setting disabled. When enabled, a warning appears; when disabled, the warning triggered by this setting does not appear. Do not submit personal data and restore the original setting.

## Incognito and Privacy

- [ ] **Locking Incognito tabs.** Preconditions: Screen lock is configured on the device; Lock Incognito tabs when you leave Vanadium is available. Check: Compare returning to Vanadium with the setting enabled and disabled. When enabled, Incognito tabs require unlocking; when disabled, the browser itself does not add this prompt.

## Files and Media

- [ ] **Downloading a file with a non-Latin original name.** Preconditions: A website provides a file with a non-Latin original name. Check: Download it without renaming and open it. The name and contents are preserved correctly.

## Network and Errors

- [ ] **Invalid certificate after a redirect.** Preconditions: A link redirects from a working HTTPS website to a website with an invalid certificate. Check: Verify that the insecure load is blocked, a warning appears and the user can return to the working site without bypassing the warning.
- [ ] **Redirect loop.** Preconditions: A URL with cyclic redirects is available. Check: Open the address and verify that an error appears instead of endless redirection, then open a working website in the same tab.
- [ ] **Blocking connections without VPN.** Preconditions: A VPN is configured and the system setting to block connections without VPN is enabled. Check: Interrupt the VPN connection, verify that a new page does not load, restore the VPN and try loading the page again.
- [ ] **Wi-Fi with a sign-in page.** Preconditions: A network with a system sign-in screen is available. Check: Open a website before and after signing in to the network; verify that Vanadium opens pages after sign-in.
- [ ] **HTTP 4xx responses.** Preconditions: URLs with known status codes 400, 403, 408, 410 and 429 are available. Check: Open the pages in turn and verify that navigation can continue. Do not require the browser to display the status code in a particular format.
- [ ] **HTTP 401 and Basic Authentication.** Preconditions: A website with HTTP Basic Authentication and valid credentials is available. Check: Cancel the prompt, retry with invalid credentials and then with valid credentials. The protected page is accessible only after successful authentication.
- [ ] **HTTP 5xx responses.** Preconditions: URLs with known status codes 500, 502 and 504 are available. Check: Open the pages, reload them and verify that a working website can be opened in the same tab. HTTP 503 followed by recovery is covered by a separate investigation.

## Vanadium WebView

Use an app that actually displays web pages within WebView and supports the feature under test. Do not expect unsupported behavior from a particular app.

- [ ] **Camera permission isolation between Vanadium and WebView.** Preconditions: A WebView app supports camera requests and a suitable site is available. Check: Allow camera access for the browser and deny it for the app; compare the results, then reverse the decisions. Denying access in one app does not affect the other.
- [ ] **Session isolation between two WebView apps.** Preconditions: Two independent apps with WebView can sign in to the same site. Check: Sign in within one app and open the site in the second app. The sign-in state is not transferred automatically.
- [ ] **Rotating the device with an unfinished form.** Preconditions: A WebView app supports restoring the form after screen rotation. Check: Fill in the form without submitting, rotate the device and verify that the entered data is preserved.
- [ ] **Microphone permission isolation between two apps.** Preconditions: Two WebView apps support microphone access. Check: Allow microphone access for only one app and open the same site in both. Access is available only in the app with permission.
- [ ] **Closing the app during file selection.** Preconditions: A WebView app supports selecting and uploading files. Check: Close the app before selecting a file, reopen it, select a file and upload it. The previous request does not affect the result.
- [ ] **Clearing data of one WebView app.** Preconditions: Two independent WebView apps have active sessions, and data in one of them can be safely deleted. Check: Clear data for one app and verify that the session in the other app is preserved.
- [ ] **Local web pages without internet access.** Preconditions: An app stores web pages locally and supports offline navigation. Check: Disconnect from the internet, open a local page and follow a local link. Both pages are accessible.
- [ ] **Canceling the save location selection.** Preconditions: A WebView app supports system file destination selection. Check: Cancel the destination selection, retry the download and open the file. The canceled download is not displayed as completed.
- [ ] **Canceling file selection and uploading a file.** Preconditions: A WebView app supports file uploads. Check: Cancel selection, verify that no file is attached, select a file again and upload it. The selected file is uploaded.
- [ ] **Uploading multiple files.** Preconditions: A WebView app supports multiple file selection and upload. Check: Select and upload several files. All selected files are received.
- [ ] **Downloading a file.** Preconditions: A WebView app supports downloads. Check: Download and open a file, then return to the app. The original page is available.
- [ ] **Network permission independence between WebView and Browser.** Preconditions: A WebView app is available and its Network permission can be changed in Android. Check: Deny Network permission only for the app, compare loading new pages in WebView and Vanadium, then restore permission. The browser continues working and WebView regains access.
- [ ] **Allowing and denying microphone access.** Preconditions: A WebView app supports initial and repeated microphone permission requests. Check: Deny the request, then grant access. When denied, the site receives no audio; when allowed, it receives audio.
- [ ] **System-level camera denial.** Preconditions: A WebView app supports camera access. Check: Verify camera access, deny access in Android and request it again. When denied, no new frames are received; restore the original permission.
- [ ] **Restoring microphone access.** Preconditions: A WebView app supports microphone access. Check: Deny microphone access in Android, request access, grant the system permission and repeat the request. No audio is available while denied; audio is available after granting the required permissions.
- [ ] **Independent camera and microphone permissions.** Preconditions: A WebView app supports separate camera and microphone requests. Check: Allow the camera, deny the microphone and make both requests. The camera works when the required permissions are granted, and the microphone is unavailable.
- [ ] **Location access.** Preconditions: A WebView app supports location requests. Check: Verify access with Android permission granted, deny it and repeat the request. No new location data is available when denied.
- [ ] **Full-screen video.** Preconditions: A WebView app supports full-screen playback. Check: Enter full-screen video, exit and repeat. The original page is available.
- [ ] **Changing the system theme.** Preconditions: A WebView app supports changing its appearance according to the system theme. Check: Switch the Android theme and check the page. It remains accessible and its appearance matches the supported theme behavior.
- [ ] **Submitting and resubmitting a web form.** Preconditions: A WebView app supports submitting text and displaying the result. Check: Submit text containing spaces and non-Latin characters, change the text and submit again. Each result matches the submitted value.
- [ ] **Browser operation after a WebView loading error.** Preconditions: A WebView app supports opening arbitrary addresses. Check: Open a non-existent address inside the app, then open a working page in Vanadium. The error does not close or replace the browser tab.
- [ ] **Invalid certificate in WebView.** Preconditions: A WebView app can open a site with an invalid certificate. Check: Open the site, do not bypass the warning and return to a working page. A page with an invalid certificate is not presented as successfully loaded.
- [ ] **WebView session is not transferred to Vanadium (high priority).** Preconditions: The same website supports signing in directly within WebView and within the browser. Check: Sign in within WebView and open the site in a regular Vanadium tab. The sign-in state is not transferred and the original WebView session is preserved.
- [ ] **Vanadium session is not transferred to WebView (high priority).** Preconditions: The same website supports signing in directly within WebView and within the browser. Check: Sign in within Vanadium and open the site inside WebView. The sign-in state is not transferred and the original browser session is preserved.

## Accessibility and Localization

- [ ] **Right-to-left interface language.** Preconditions: Localization in a right-to-left language is available. Check: Verify rendering of the address bar, menu and dialogs, and accessibility of buttons and text.
- [ ] **TalkBack in a WebView form.** Preconditions: A WebView app supports web form submission. Check: With TalkBack, find the field and button, enter text and submit. The elements are available for TalkBack to read and form submission works.
- [ ] **Copying bidirectional text.** Preconditions: A page contains right-to-left text, Latin characters and digits. Check: Copy a fragment to another app and verify that the characters are preserved.
- [ ] **Entering Chinese characters.** Preconditions: A keyboard with Chinese input is available. Check: Enter text, confirm a keyboard suggestion and submit the form. Selecting a suggestion does not submit the form by itself, and the resulting characters are correct.
- [ ] **Using an external keyboard with a web form.** Preconditions: An external keyboard is connected. Check: Navigate between fields using Tab and Shift+Tab, enter text and submit the form. Focus and input correspond to the selected fields.
- [ ] **Zooming a page with a web form.** Preconditions: A web form and the zoom setting are available. Check: Change the zoom, verify that all fields and the submit button are accessible, submit the form and restore zoom.

## Updates and Recovery

### Browser and WebView Updates

Run when compatible builds and a supported update are available. Detailed steps are available in the Test Case links.

- [ ] Verify Browser and WebView versions, the active WebView provider and page loading after an update. [Test Case](../test_suites/updates_recovery.md#verifying-vanadium-browser-and-webview-versions-after-an-update)
- [ ] Verify that regular tabs, the bookmark and history are preserved. [Test Case](../test_suites/updates_recovery.md#preserving-tabs-bookmarks-and-history-after-an-update)
- [ ] Verify that closed Incognito tabs are not restored and the visit is absent from regular history. [Test Case](../test_suites/updates_recovery.md#closed-incognito-tabs-after-an-update)
- [ ] Open the file downloaded before the update from Downloads and Files. [Test Case](../test_suites/updates_recovery.md#preserving-downloaded-files-after-an-update)
- [ ] Verify that the previously set site permission is preserved. [Test Case](../test_suites/updates_recovery.md#preserving-and-changing-site-permissions-after-an-update)
- [ ] Change a site permission and verify that it is preserved after relaunch. [Test Case](../test_suites/updates_recovery.md#preserving-and-changing-site-permissions-after-an-update)
- [ ] Verify that the search engine is preserved and perform a search. [Test Case](../test_suites/updates_recovery.md#preserving-the-search-engine-after-an-update)
- [ ] Verify that tab group names and tabs within them are preserved. [Test Case](../test_suites/updates_recovery.md#preserving-tab-groups-after-an-update)
- [ ] Verify that account sign-in is preserved. [Test Case](../test_suites/updates_recovery.md#preserving-sign-in-state-after-an-update)
- [ ] Verify that Network permission remains denied, that a new page does not load and that access can be restored. [Test Case](../test_suites/updates_recovery.md#preserving-denied-network-permission-after-an-update)
- [ ] Verify opening pages and following links within a WebView app. [Test Case](../test_suites/updates_recovery.md#webview-after-an-update)

### Other Additional Checks

- [ ] **Clearing Vanadium data.** Preconditions: A separate profile or device where browser data can be safely deleted. Check: Save a bookmark and change a setting, clear data in Android settings and launch the app. Existing local data and settings are reset.
- [ ] **Bookmarks in two profiles after an update.** Preconditions: Two Android profiles and a suitable update are available. Check: Create different bookmarks before the update and check each profile afterward. Bookmarks are preserved and do not mix between profiles.
- [ ] **Preserving WebView JIT settings after an update.** Preconditions: A suitable WebView update is available; both builds support the system JIT setting and exceptions. Check: Record the settings, update WebView, verify that they are preserved and pages open. Actual JIT execution is covered in Investigation.
- [ ] **Clearing WebView app data without clearing Browser data.** Preconditions: Browser and WebView have independent sessions; the app data can be deleted. Check: Clear WebView app data, verify that its session is reset and the browser session is preserved.
- [ ] **Separate WebView update.** Preconditions: A separate supported WebView update is available. Check: Verify both component versions, the browser's saved tabs and bookmark, and WebView functionality after the update.
- [ ] **Canceling an update before installation.** Preconditions: The update channel allows canceling before installation. Check: Use the built-in cancellation option without forcibly interrupting installation. The previous version launches and data is accessible.
- [ ] **JavaScript and JIT rules after an update.** Preconditions: A suitable update, saved exceptions and a website where regular JavaScript behavior can be verified are available. Check: Compare the rules before and after the update and verify regular JavaScript behavior. Do not infer actual JIT execution from the toggle alone.
- [ ] **WebView session and form after an update.** Preconditions: A WebView update is available and an app supports sign-in and a form. Check: Verify that sign-in is preserved when the app is designed to retain sessions, and verify form submission after the update.
- [ ] **Site permission enforcement after an update.** Preconditions: A suitable update and two sites for testing microphone access are available. Check: Save an allowance for one site and a denial for the other, update the browser and verify access. Change one decision, relaunch and repeat the check.
- [ ] **WebView after a force stop: session and form.** Preconditions: A WebView app supports session persistence and form submission. Check: Force stop the app, relaunch it and verify that sign-in is preserved and form submission works.

## Additional Configurations

- [ ] **Downloading with low storage.** Preconditions: A separate device or emulator configuration where low storage can be safely tested is available. Check: Download a file that does not fit, verify the incomplete download, free storage and retry the download. The file downloads and opens after freeing storage.
- [ ] **Operation on a foldable device.** Preconditions: A supported foldable device or suitable emulator is available. Check: Resize the Vanadium window and check page rendering, the tab list and menu. The app remains accessible in both sizes.

- [ ] **Availability of tab closure through Delete browsing data with multiple windows.** Open two Vanadium windows and go to `Settings` → `Privacy and security` → `Delete browsing data`. The `Tabs` option is unavailable and the explanation `Can’t be closed across multiple windows` is displayed. Close the extra window, reopen the section and verify that the option is available again. Do not delete data.

### GrapheneOS Updates

- [ ] **Browser and WebView after a GrapheneOS update.** When a supported update is available, verify component versions, the WebView provider, bookmark preservation, and navigation within the browser and a WebView app. [Test Case](../test_suites/additional_configurations.md#vanadium-browser-and-webview-after-a-grapheneos-update)
- [ ] **Bookmarks in different profiles after a GrapheneOS update.** When an update and two profiles are available, verify that different bookmarks are preserved in each profile. [Test Case](../test_suites/additional_configurations.md#bookmark-preservation-across-profiles-after-a-grapheneos-update)

## Shortcuts and Web Apps

- [ ] **Installed web app operation without internet access.** Preconditions: An installed web app supports offline access to a particular page. Check: Open that page with internet access and wait for the required data to be saved. Disconnect from the internet and reopen the page within the web app. Restore the connection and open a new page. Expected result: The page with offline support is accessible without the internet. The new page opens once connectivity is restored.
