# Vanadium - Investigation Checklist

Clarify the expected behavior or reproduction method. Record the build, conditions and results. Once confirmed, move reproducible checks to Regression or Additional Checks.

Applications and websites: [Test Data](../test_data.md).

## Site Permissions and Vanadium Controls

- [ ] **Camera permissions across ports on the same domain.** Open two HTTPS addresses on the same domain with different ports. Allow camera access on the first and request access on the second. Verify that the permissions are independent.
- [ ] **NFC, USB, Serial and HID.** For each available feature, compare granting and denying access separately on a website with a compatible device.
- [ ] **Clipboard.** On a site that reads the clipboard programmatically, compare granting and denying permission. Test clipboard reading separately from manually pasting text.
- [ ] **Your device use.** Determine what site action triggers the prompt. Compare granting and denying permission.
- [ ] **Local network.** On a site that accesses a device on the local network available for testing, compare granting and denying access.
- [ ] **Apps on device.** Determine when a site requests access and what information it receives when access is granted or denied.
- [ ] **Background sync.** On a site supporting background sync, perform an action offline and restore connectivity. Compare the results with background sync allowed and blocked.
- [ ] **WebAssembly and JavaScript JIT.** Compare WebAssembly behavior with JIT enabled and disabled on a page with a known calculation result.
- [ ] **Filtering after an update.** Compare loading a resource before and after updating the Vanadium configuration, using the same confirmed filtering rule.
- [ ] **Regional filter lists.** Compare loading a resource blocked by a specific regional list and a regular resource before and after changing the language and applying the filters.
- [ ] **WebRTC policy.** Compare the actual connection method between controlled WebRTC peers under different settings.
- [ ] **Cross-origin referrer policy.** Follow a link to another site that displays information about the referring page. Compare the received information under different browser settings, taking the source site's policy into account.
- [ ] **Protected content.** On a compatible device, compare DRM-protected video playback with the default setting, when allowed and when blocked. Play a regular video for comparison.
- [ ] **Access payment methods.** On a site supporting this feature, compare the information available with the setting enabled and disabled. Use demo payment data without completing a payment.
- [ ] **Third-party sign-in.** On a site that supports signing in through another service, compare the prompt, cancellation and successful sign-in under different settings.
- [ ] **Auto-verify.** Determine which sites and actions use this feature. Compare behavior with the setting enabled and disabled.
- [ ] **CAPTCHAs and browser checks.** Open the same sites under the same network conditions in regular mode and Incognito. Compare the outcome and repeated challenges. A CAPTCHA appearing is not in itself a defect.
- [ ] **Temporary permission duration.** Clarify how Allow while visiting the site and Allow this time behave for camera, microphone and location after reloading, navigating away, closing all tabs for the site and reopening it.
- [ ] **Sign-in within embedded content.** Compare signing in to a website embedded in another site with opening it directly. Check the impact of blocking third-party cookies and, if an Embedded content prompt appears, allowing and denying access.
- [ ] **Automatically remove permissions.** In a separate profile, compare actual permission revocation for a recently visited site and a site that has not been visited for some time. Determine the interval after which the rule applies.
- [ ] **Re-enabling the camera in Android.** While the camera is in use, disable and re-enable system access. Determine whether the image resumes without a page reload or another request.

## Tabs, Bookmarks and Browser Settings

- [ ] **Preserving Incognito tabs.** Check returning to Incognito separately after locking the device and after force stopping Vanadium.
- [ ] **Moving a nested bookmark folder.** Move a folder containing a subfolder and a bookmark. Compare the structure, bookmark name and address before and after moving it.
- [ ] **Repeated bookmark import.** Import the same file twice, compare the number of entries, names and addresses, and verify that they open. Separately import entries with the same URL and different names. Determine how duplicates are handled.
- [ ] **Automatic tab archiving.** With a selected interval, compare how a long-unused tab and group move to Inactive with the behavior of an active tab.
- [ ] **Reading list offline.** Add a page with the status Unread - Available offline. Disconnect from the internet, open the entry by tapping it and using Open in new tab. If an error occurs, repeat with internet access. Compare with a separately downloaded page.
- [ ] **Tab search in Incognito.** Determine whether tab search is available in Incognito. If available, compare searching for a regular and an Incognito tab with identical titles and different addresses in each mode.
- [ ] **Saved group after relaunch.** Close a saved group, relaunch Vanadium, reopen the group from the saved groups list and check its tabs.
- [ ] **New tab page cards.** Determine the conditions under which Continue with this tab, Safety Check and Vanadium tips appear.
- [ ] **Archive duplicate tabs.** Open the same URL in several tabs. Compare how duplicates move to Inactive with the setting enabled and disabled; verify which copy remains active.
- [ ] **Automatically close inactive items.** Compare the setting's behavior for tabs and groups that have been in Inactive for the period specified in the UI. Use tabs that can be safely closed.

## Android and Custom Tabs Integration

- [ ] **sms: links.** Open a link containing a phone number. Check whether an SMS app opens, whether the number is passed to it and whether the user can return to the browser without sending a message.
- [ ] **Open external links in incognito.** Compare the opening mode for Custom Tabs, system web searches and text shared using Share with the setting enabled and disabled. If searching selected text from another app is available, check it separately. Record where the page opens and whether the visit appears in regular history.
- [ ] **Sign-in methods.** In an app that supports sign-in through WebView, Custom Tab and the browser, test each method separately.
- [ ] **Closing a Custom Tab during sign-in.** In an app with a known web sign-in method, close the Custom Tab before confirmation and complete sign-in in a separate attempt. Compare the result in the source app.

## Files and Media

- [ ] **Android background restrictions.** Start downloading a file, restrict Vanadium background activity and send the browser to the background. Return, remove the restriction and check the download state and retry.
- [ ] **PDF delivery by websites.** Compare server responses for displaying a PDF in the browser and downloading it. Check the effect of Automatically open PDFs on both options.
- [ ] **Downloading a large file from a web app.** On the same device and network, download the same file through a web app and a direct HTTPS link. Compare the file size or checksum. If a failure occurs, record the error and versions.
- [ ] **Resuming an interrupted download.** Compare download recovery on servers with and without support for resuming downloads. Determine when a download resumes or starts again.
- [ ] **Replacing a downloaded file.** Determine whether a file with the same name can be replaced instead of saving a copy. If possible, confirm the replacement and verify the contents.
- [ ] **Renaming a downloaded file.** Rename a file using Files and check its name and availability in Downloads. Determine whether renaming is available in the browser and what is shared after renaming.
- [ ] **Audio in two apps.** Start audio playback in Vanadium and then in another app. Determine when playback pauses and resumes when returning.
- [ ] **Closing a form with an attached file.** Attach a file, close the tab without submitting, reopen the form and submit another file. Verify from the server data that only the second file was received.
- [ ] **File integrity after upload.** Upload files with spaces or identical names to a site that allows checking received files. Compare their names and sizes or checksums with the originals.
- [ ] **Copy image with link.** Determine where an image and its link can be pasted together using Copy image with link in Sharing image. Verify the clipboard contents.

## Network and Errors

- [ ] **Secure DNS.** On a network where the DNS server in use can be identified, compare queries with different Secure DNS settings. Use an uncached domain and account for system DNS. Restore the original setting.
- [ ] **DNS failure.** Cause a name resolution error for a selected domain. Restore DNS and reopen the same address. Compare with Secure DNS if needed.
- [ ] **Unavailable server.** Stop a server available for testing while DNS remains operational. Open the site, restore the server and reload the page.
- [ ] **HTTP 503.** Trigger HTTP 503, restore a normal server response and reload the same page.

## Data Transfer Between Browsers

- [ ] **Passwords.** Determine whether password import and export are supported. If available, test transferring demo account credentials.
- [ ] **Autofill data.** Determine whether transferring autofill data is supported. Identify which data belongs to the browser and which is stored by the Android system provider.
- [ ] **Browsing history.** Determine whether history can be imported and exported between Vanadium and another browser.
- [ ] **Reading list in bookmark export.** Determine whether Reading list entries are included in the export. If so, check the destination section, addresses and read statuses after import.
- [ ] **Tabs and groups.** Determine whether transferring tabs and groups between browsers is supported. Distinguish transferring a group's structure from sharing individual links.
- [ ] **Cookies and sessions.** Determine whether a built-in feature for transferring cookies and sessions exists. Test it only if support is confirmed, using demo accounts.
- [ ] **Browser availability in Share.** If Vanadium or another browser is not displayed in Share when sharing a link, determine the conditions for appearing in the list and available ways to open the link. Check both directions.

## Vanadium WebView

- [ ] **Page failure in WebView and Browser.** If a page fails or hangs, open the same page in Vanadium Browser and an app confirmed to use Android WebView. Determine whether the failure is related to the page, WebView or the app.
- [ ] **Per-app WebView JIT settings.** Compare WebView behavior with the system JIT setting and an app exception. Change an exception for one app and check another app's setting. Verify actual JIT behavior separately from the toggle.
- [ ] **JavaScript in WebView.** In an app with a configurable JavaScript setting, open a page containing static text and a JavaScript action. Compare execution with JavaScript allowed and blocked.
- [ ] **Independence of two WebViews.** Open different pages in two independent WebViews of one app. Compare the history and navigation of each.
- [ ] **DOM storage persistence after relaunch.** With DOM storage allowed, save a value on a page, relaunch the app and check the value.
- [ ] **Blocking DOM storage.** Compare data persistence with local storage allowed and blocked in WebView.
- [ ] **Closing WebView during loading.** Close a WebView screen while a response is delayed, open another screen and verify that the late response does not replace its content.
- [ ] **File integrity in WebView.** Upload one file and then multiple files from WebView. On the server, compare the received file names and checksums with the originals.
- [ ] **Backgrounding during form submission.** Submit a form once, send the app to the background and return. Verify the number of requests using server data.
- [ ] **Separate WebView window.** In an app supporting separate windows, open a link that requests a new window. Check the opening of the new screen and returning to the original screen.
- [ ] **Form state between screens.** Select a value in a form, navigate to another screen and return. Compare the retained and submitted values with the expected app behavior.
- [ ] **Leaving a form with an attached file.** Attach a file and leave the form without submitting. Verify from server data that no upload occurred; repeat with submission and check that there is one request.
- [ ] **Draft after a network error.** In an app that saves drafts locally, trigger a submission error by making the server unreachable. Check whether the text is retained.
- [ ] **New address during loading.** Open a new URL in the same WebView while the first page is awaiting a response. Verify that the late response does not replace the new page.
- [ ] **Selecting a file in another form after cancellation.** Cancel file selection in the first form, then select and submit a file in the second form. Check which handler received the file.
- [ ] **Switching networks while opening a second WebView.** While the response on the second screen is delayed, switch from Wi-Fi to mobile data. Check the second screen and returning to the first.
- [ ] **Network loss after form acceptance.** Submit a form to a server that returns a delayed response. Disconnect after the record is created but before receiving confirmation, restore the connection without resubmitting, and compare the number of records.
- [ ] **Permission prompts in WebView and Browser.** Compare camera, microphone and location prompts in different WebView apps and Vanadium. Clarify which level requests permission, granting access again and app-specific differences.

## Accessibility and Localization

- [ ] **Download confirmation with TalkBack.** Determine which downloads trigger confirmation. Locate and select cancellation using TalkBack. Verify that a canceled file is not listed as a completed download.

## Updates and Recovery

- [ ] **Low RAM.** Determine a reproducible way to create memory pressure without deleting data. Check browser launch, opening a page and preservation of bookmarks and settings.
- [ ] **System backup.** Determine which Vanadium data is included in system backups. Distinguish backup from browser synchronization.
- [ ] **Reading list after an update.** If read statuses are confirmed to be supported, save a page and its status. After updating, check the entry, address and status.
- [ ] **localStorage after an update.** Save a value on a site and update Vanadium without clearing data. Reopen the site and check the value.

## Additional Configurations

- [ ] **Importing an unsupported format.** Try selecting a different file format using Import bookmarks. If the file cannot be selected, check file filtering; if it can be selected, check the result and preservation of existing bookmarks. This is separate from importing a corrupted HTML file.

## Shortcuts and Web Apps

- [ ] **First launch of a web app without offline data.** Install a web app that does not cache its start page for offline use. Disconnect from the internet before the first launch and clarify the error or offline fallback displayed. Restore connectivity and launch it again.
