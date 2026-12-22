# Vanadium - Smoke Checklist

Test Browser and WebView separately. Update checks are additional checks for when a suitable update is available and are not part of the basic smoke test. Run Conditional Checks when the required conditions are available.

## Browser

- [ ] Launch Vanadium and open an HTTPS page.
- [ ] Follow a link to another website and go back.
- [ ] Perform a search using the address bar.
- [ ] Open two tabs and switch between them.
- [ ] Close one tab and verify that the other remains open.
- [ ] Bookmark a page and open it from `Bookmarks`.
- [ ] Copy the page address and verify the copied URL.
- [ ] Download a file and open it using `Open` in the `File downloaded` message and from `Downloads`.
- [ ] Select a file for upload on a website and verify that it is attached.
- [ ] Play a video with sound on a website.
- [ ] Open a link from a third-party app in Vanadium.
- [ ] Open an HTTPS link from a message in Messaging in Vanadium.
- [ ] Open a link from a third-party app in a Custom Tab, verify the `Running in Vanadium` label, close the tab and verify that the original app is displayed.
- [ ] Open `Settings`, open a settings section and go back.
- [ ] Open a page not previously visited in regular mode in Incognito. Close the Incognito tabs and verify that the page is absent from regular browsing history.
- [ ] Allow a website to access the microphone and verify that it receives audio.
- [ ] On a site without a saved permission decision, deny microphone access and verify that the site receives no audio.
- [ ] Open a website with an invalid certificate and verify the warning without proceeding past it.
- [ ] Open a page without an internet connection. Restore the connection and reload the page.
- [ ] Restart the browser and open a previously saved bookmark.
- [ ] Open a link that redirects and verify the final address.
- [ ] Sign in to a website in a regular tab and verify that the same site is not signed in when opened in Incognito.
- [ ] Send the browser to the background, return to it and follow a link on the open page.

## WebView

- [ ] Verify that `Vanadium System WebView` is selected in `WebView implementation`.
- [ ] Open an HTTPS page in an app that uses WebView.
- [ ] Follow a link to another page within WebView and return to the previous page.
- [ ] Verify that the page loads after the internet connection is restored.
- [ ] Send the app with an open WebView to the background, return to it and open another page within WebView.

## Update (Additional Checks)

- [ ] Verify the Vanadium Browser and WebView versions after the update.
- [ ] Open a previously saved bookmark and verify that the site setting is preserved.
- [ ] Open a page in the same WebView app used before the update.
- [ ] Open a file downloaded before the update from `Downloads` and verify its contents.

## Conditional Checks

- [ ] Verify content filtering on a page with a resource blocked by an active rule.
- [ ] Verify that data from the owner user profile is unavailable in an additional profile.
- [ ] Sign in to a site with a passkey when a system credential provider is configured.
- [ ] Download a web page using the Vanadium menu, disconnect from the internet, open the saved page from `Downloads` and verify the `Offline` label.
- [ ] With PDF Viewer available, enable `Automatically open PDFs`, download a PDF and verify that it opens automatically. Restore the original setting.
- [ ] With `Open external links in incognito` enabled, open a link from another app and verify the tab mode.
- [ ] Verify navigation through the address bar and links with TalkBack.

The basic smoke test does not pass if the browser or WebView fails a critical scenario.
