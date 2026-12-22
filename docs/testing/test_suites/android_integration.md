# Android Integration

Applications and websites: [Test Data](../test_data.md).

## Opening a link with the default browser

### Preconditions

- A link in another app opens in a browser rather than a separate app.

### Steps

1. Set Vanadium as the default browser.
2. Open the link from the other app.
3. Check the URL and return to the original app.

### Expected Result

- The intended page is open in Vanadium. Returning opens the original app screen.

---

## Custom Tab and returning to the app

### Preconditions

- An app opens links in a Vanadium Custom Tab.

### Steps

1. Open a link from the app.
2. Follow a link to another page.
3. Open the Custom Tab menu and check the `Running in Vanadium` label.
4. Close the Custom Tab and reopen the first link from the app.

### Expected Result

- The link opens in a Vanadium Custom Tab. Closing it returns to the original app. Reopening the link displays the requested page.

---

## Sharing a URL from the Share menu

### Preconditions

- An app can receive a link using Share.

### Steps

1. Open a website and select `Share`.
2. Close the menu without selecting an app.
3. Repeat the action and select the receiving app.
4. Compare the shared link with the URL of the open page.

### Expected Result

- The original page remains open after cancellation. The receiving app receives the correct URL.

---

## Changing the default browser

### Preconditions

- Another browser is installed. Messaging contains a link that opens in a browser.

### Steps

1. Set Vanadium as the default browser.
2. Open the link from Messaging.
3. Set another browser as the default and open the same link.
4. Set Vanadium as the default browser again and open the link.

### Expected Result

- The link opens in the selected browser each time. The page URL is the same.

---

## Opening a verified Android App Link

### Preconditions

- An app supports opening links to its website. Vanadium is the default browser.

### Steps

1. In Android settings, enable `Open supported links` for the app.
2. Open a supported link.
3. Disable `Open supported links` and reopen the same link.

### Expected Result

- When the setting is enabled, the link opens in the app. When the setting is disabled, the link opens in Vanadium.

---

## Opening a Custom Tab in the full browser

### Preconditions

- An app opens regular Vanadium Custom Tabs.

### Steps

1. Open a link in a Custom Tab.
2. Follow a link to another page.
3. Open the menu and select `Open in Vanadium browser`.
4. Compare the URL with the URL of the page in the Custom Tab.

### Expected Result

- Vanadium opens the last page in the Custom Tab, not the initial link.

---

## Canceling link sharing from a Custom Tab

### Preconditions

- An app opens Vanadium Custom Tabs with the Share action.

### Steps

1. Open a website in a Custom Tab.
2. Select `Share`.
3. Close the menu without selecting an app.

### Expected Result

- The Custom Tab remains open on the same page. Nothing is sent.

---

## Opening a link from the Android Share menu

### Preconditions

- An app allows sharing a link, and Vanadium is available in the Share menu.

### Steps

1. Select a link in the other app and open `Share`.
2. Select Vanadium.
3. Check the URL that opens.

### Expected Result

- The shared link opens in Vanadium.

---

## Opening a phone number from a page without calling

### Preconditions

- A website contains a phone number link.

### Steps

1. Tap the phone number link.
2. Check the number in the Phone app.
3. Return to Vanadium without making a call.

### Expected Result

- The Phone app displays the number from the link. The original page is open after returning.

---

## Opening an email link without sending an email

### Preconditions

- A website contains an email address link, and an email app is installed.

### Steps

1. Tap the link.
2. Check the recipient address in the new email.
3. Return to Vanadium without sending the email.

### Expected Result

- The recipient address matches the link. The original page remains open.

---

## External links from two apps while a regular session is open

### Preconditions

- Two apps can open links in Vanadium.

### Steps

1. Open a regular Vanadium tab and enable `Open external links in incognito`.
2. Open different links from the first app and then the second app.
3. Check the URLs and mode of both tabs.
4. Check the original regular tab.

### Expected Result

- Both links open in Incognito. The original regular tab is preserved.

---

## Returning from each of two Custom Tabs

### Preconditions

- Two apps open links in Vanadium Custom Tabs.

### Steps

1. Open a link in a Custom Tab from the first app.
2. Use the recent apps list to switch to the second app and open a different link in a Custom Tab.
3. Close the second Custom Tab.
4. Use the recent apps list to return to the first Custom Tab and close it.

### Expected Result

- Each Custom Tab displays its own page. Closing each tab opens the app that launched it.

---

## Sharing selected text instead of the page URL

### Preconditions

- An app can receive selected text.

### Steps

1. Select part of the text on a website.
2. Select `Share` from the text selection menu.
3. Select the receiving app and compare the text.

### Expected Result

- The selected text is shared, not a link to the page.

---

## Regular session when opening a site in a Custom Tab

### Preconditions

- An account on a website is available, and an app can open the site in a regular Vanadium Custom Tab.

### Steps

1. Sign in to the website in a regular Vanadium tab.
2. Open the same site in a Custom Tab from the app.
3. Check the sign-in state.
4. Close the Custom Tab.

### Expected Result

- The user remains signed in within the regular Custom Tab. Closing it opens the original app.

---

## Sharing the current URL after navigating within a Custom Tab

### Preconditions

- An app opens Vanadium Custom Tabs with the Share action. An app can receive the shared link.

### Steps

1. Open the first page in a Custom Tab.
2. Follow a link to another page.
3. Select `Share` and the receiving app.
4. Check the shared URL, return and close the Custom Tab.

### Expected Result

- The URL of the currently open page is shared, not the initial one. Closing the Custom Tab returns to the original app.

---

## Reopening an external link after disabling external Incognito

### Preconditions

- A link in another app opens in Vanadium.

### Steps

1. Enable `Open external links in incognito` and open the link from the other app.
2. Check the tab mode and leave the tab open.
3. Disable the setting and reopen the same link from the same app.
4. Check the URL and mode of the new tab, then check the Incognito tab list.

### Expected Result

- The first tab is open in Incognito and is preserved. The second opens in regular mode with the same URL.

---

## Copying the final URL from a Vanadium Custom Tab

### Preconditions

- A redirect link opens in a Vanadium Custom Tab. `Copy Link` is available in the menu.

### Steps

1. Open the link and wait for the redirect to the final page.
2. Select `Copy Link`.
3. Paste the copied URL into a text field and compare it with the final URL.

### Expected Result

- The URL of the open page is copied, not the initial link.

---

## Opening a link from an SMS in Messaging

### Preconditions

- Messaging contains an SMS with a link. Vanadium is the default browser.

### Steps

1. Open the conversation and tap the link in the SMS.
2. Check the URL and page content.
3. Return to Messaging.

### Expected Result

- The intended page opens in Vanadium. The same conversation is open after returning.

---

## Opening a link from an MMS in Messaging

### Preconditions

- Messaging contains an MMS with a link containing query parameters and a fragment. The link does not redirect to another URL. Vanadium is the default browser.

### Steps

1. Open the conversation and tap the link in the MMS.
2. Check the page content.
3. Copy the URL and compare it with the original link.

### Expected Result

- The page opens using the full URL, including its query parameters and fragment.

---

## Sharing a link from Vanadium to Messaging

### Preconditions

- Messaging is available in the Share menu.

### Steps

1. Open a website in Vanadium.
2. Select `Share` → Messaging.
3. Select a conversation or recipient if necessary.
4. Check the link in the message field and return to Vanadium without sending it.

### Expected Result

- The message field contains the full page URL. The message is not sent. The original page is open in Vanadium.

---

## Sharing a link from another browser to Vanadium

### Preconditions

- Another installed browser allows sharing links using Share.

### Steps

1. Open a website in the other browser.
2. Select `Share` → Vanadium.
3. Check the URL of the page that opens.
4. Return to the original browser.

### Expected Result

- The correct URL opens in Vanadium. The original page in the other browser is preserved.

---

## Opening the current page in Incognito using Share

### Steps

1. Open a website in a regular tab.
2. Tap the address bar.
3. Tap the Share icon.
4. Select the Vanadium app corresponding to the current build.
5. Open the Incognito tab list.

### Expected Result

- The website opens in a new Incognito tab.
- The page URL matches the original.
- The original tab remains open in regular mode.

---

## Opening a page in another browser using Share

### Preconditions

- Another installed browser is available in the Share menu.

### Steps

1. Open a website in a regular Vanadium tab.
2. Select `Share` and the other browser.
3. Check the URL of the page that opens and return to Vanadium.
4. Repeat the actions for an Incognito tab.

### Expected Result

- The correct URL opens in the other browser in both cases. The original Vanadium tabs remain open.

---

## Attaching a photo from the system camera on a website

### Preconditions

- A website allows taking a photo using the system camera and attaching it without uploading it.

### Steps

1. Open the website and select the option to add a photo using the camera.
2. If Android requests permission, grant it.
3. Take a photo and confirm its use.
4. Check the attached photo on the website.

### Expected Result

- The system camera app opens. After confirmation, the photo is displayed on the original website. The photo is not uploaded.

---

## Canceling a photo attachment from the system camera

### Preconditions

- A website allows attaching a photo using the system camera.

### Steps

1. Open the website and select the option to add a photo using the camera.
2. Close the camera without taking a photo.
3. Check the original page.

### Expected Result

- The same page opens. No new photo is attached.
