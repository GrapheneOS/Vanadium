# Accessibility and Localization

Applications and websites: [Test Data](../test_data.md).

After completing the TalkBack checks, turn it off if it was off before testing. Restore the original values after changing system settings.

## Opening a page with TalkBack

### Preconditions

- TalkBack is enabled.

### Steps

1. Open Vanadium.
2. Use TalkBack to find the address bar, enter a URL and open the website.
3. Find a link on the page and double-tap it to open it.

### Expected Result

- TalkBack announces the address bar and the link.
- The intended page opens.

---

## Managing tabs with TalkBack

### Preconditions

- TalkBack is enabled.
- Different pages are open in several tabs.

### Steps

1. Use TalkBack to open the tab list.
2. Switch between tabs.
3. Return to the tab list and close one tab.

### Expected Result

- TalkBack announces the tabs and available actions.
- Only the selected tab is closed.

---

## Permission prompt with TalkBack

### Preconditions

- TalkBack is enabled.
- A website can request access to the microphone. No permission decision has been saved for the site.

### Steps

1. Open the site and request microphone access.
2. Use TalkBack to read the prompt and available options.
3. Double-tap the option to deny access.

### Expected Result

- TalkBack announces the site, the requested permission and the available options.
- The microphone is unavailable to the site after access is denied.

---

## Increasing the system font size

### Steps

1. Increase the font size in Android settings.
2. Open the Vanadium menu, tab list and Site settings.
3. Check text rendering and access to UI elements.
4. Restore the original font size.

### Expected Result

- Text is readable and UI elements are accessible. Content can be scrolled when necessary.

---

## Rotating the device while entering text

### Preconditions

- Auto-rotate is enabled.
- A website has a text input field.

### Steps

1. Enter text in the field on the website.
2. Rotate the device to landscape and back.
3. Check the contents of the field.

### Expected Result

- The entered text is preserved.
- The field remains accessible.

---

## Displaying and copying text with different characters

### Steps

1. Open a page containing characters from different languages and emoji.
2. Select and copy a portion of the text.
3. Paste the text into another app.

### Expected Result

- The characters are displayed correctly.
- The pasted text matches the copied text.

---

## Changing the interface language

### Steps

1. Change the Vanadium interface language.
2. Open the menu, Site settings and the Delete browsing data dialog.
3. Check the text and buttons.
4. Close the dialog without deleting any data and restore the original language.

### Expected Result

- The interface is displayed in the selected language where translations are available.
- Labels and buttons are accessible, and text does not overlap other elements.

---

## Opening bookmarks with TalkBack

### Preconditions

- TalkBack is enabled.
- Different bookmarks have been saved.

### Steps

1. Use TalkBack to open Bookmarks.
2. Find the desired bookmark.
3. Double-tap it to open it.

### Expected Result

- TalkBack announces bookmark names.
- The selected page opens.

---

## Using a Custom Tab with TalkBack enabled

### Preconditions

- TalkBack is enabled.
- An app opens links in a Vanadium Custom Tab.

### Steps

1. Open a link in a Custom Tab.
2. Use TalkBack to find a link on the page and follow it.
3. Find the Custom Tab close button and close the tab.

### Expected Result

- TalkBack announces the link and the close button.
- Closing the tab returns to the original app.

---

## Permission prompt with increased display size

### Preconditions

- A website can request microphone access. No permission decision has been saved for the site.

### Steps

1. Increase the display size in Android settings.
2. Request microphone access on the website.
3. Check the prompt layout and select the option to deny access.
4. Restore the original display size.

### Expected Result

- The text and available options are accessible.
- The site does not gain microphone access after denial.

---

## Canceling data deletion with increased font size

### Preconditions

- History contains a previously visited page.

### Steps

1. Increase the font size in Android settings.
2. Open Delete browsing data.
3. Close the dialog without deleting any data.
4. Open History and find the previously visited page.
5. Restore the original font size.

### Expected Result

- The dialog and the cancel action are accessible.
- The visited page remains in History.

---

## Managing regular and Incognito tabs with increased font size

### Preconditions

- A regular tab and an Incognito tab are open.

### Steps

1. Increase the font size in Android settings.
2. Open the tab list and switch between regular and Incognito tabs.
3. Close only the Incognito tab.
4. Restore the original font size.

### Expected Result

- Switching between modes and closing tabs are possible.
- The regular tab remains open.

---

## Rotating the screen while a permission prompt is open

### Preconditions

- Auto-rotate is enabled.
- A website can request microphone access. No permission decision has been saved for the site.

### Steps

1. Request microphone access on the website.
2. Rotate the device without responding to the prompt.
3. If the prompt remains open, deny access. If it closes, request access again and deny it.

### Expected Result

- Permission is not granted automatically when the device is rotated.
- The prompt can be denied, or access can be requested again.

---

## Bookmark preservation when changing the language

### Preconditions

- A bookmark has been saved.

### Steps

1. Change the Vanadium interface language.
2. Open Bookmarks.
3. Find and open the previously saved bookmark.
4. Restore the original language.

### Expected Result

- The bookmark is preserved.
- The same website opens.

---

## Switching between regular and Incognito tabs with TalkBack

### Preconditions

- TalkBack is enabled.
- A regular tab and an Incognito tab are open.

### Steps

1. Use TalkBack to open the tab list.
2. Switch to Incognito and back.

### Expected Result

- TalkBack allows the user to distinguish between regular and Incognito mode.
- Both tab lists are accessible.

---

## Dismissing the keyboard while filling in a field

### Preconditions

- A website has an input field near the bottom of the page.

### Steps

1. Open a page and follow a link to a page with an input field.
2. Scroll to the field, tap it and enter text.
3. Perform the Android Back action.
4. Check the contents of the field and perform the Back action again.

### Expected Result

- The field remains accessible for input while the keyboard is open.
- The first Back action dismisses the keyboard, and the text remains in the field.
- The second Back action returns to the previous page.

---

## Changing the default page zoom

### Preconditions

- A website has no custom zoom setting.

### Steps

1. Open the website.
2. Open Settings → Accessibility.
3. Change Default zoom and check Preview.
4. Return to the website and check the page zoom.
5. Restore the original zoom.

### Expected Result

- The Default zoom value and text size in Preview change.
- The selected default zoom is applied to the site.

---

## Showing the zoom option in the menu

### Steps

1. Open Settings → Accessibility.
2. Enable Show zoom option in main menu.
3. Open a web page and the browser menu.
4. Disable the setting and reopen the menu.
5. Restore the original setting.

### Expected Result

- When the setting is enabled, page zoom can be changed from the menu.
- When the setting is disabled, the option is absent from the menu.

---

## Saving and resetting per-site zoom

### Preconditions

- Two websites have no custom zoom settings.

### Steps

1. Open two different websites and set a different zoom level for each.
2. Open Settings → Accessibility → Saved zoom for sites.
3. Remove the saved zoom for the first site.
4. Reopen both sites.
5. Remove the saved zoom for the second site.

### Expected Result

- The first site is displayed at the default zoom.
- The second site retains its custom zoom.

---

## Bottom address bar with increased font size

### Steps

1. In Settings → Address bar, select Bottom.
2. Increase the font size in Android settings.
3. Return to Vanadium, enter a URL and open the site.
4. Open the browser menu.
5. Restore the original address bar and font settings.

### Expected Result

- The address bar and menu are accessible.
- A URL can be entered and the page opened.

---

## TalkBack focus after closing the menu

### Preconditions

- TalkBack is enabled.

### Steps

1. Use TalkBack to find and open the browser menu.
2. Close the menu using the Android Back action.
3. Use TalkBack to find the menu button and open the menu again.

### Expected Result

- TalkBack focus does not remain on items in the closed menu.
- The menu can be reopened.

---

## Selecting a file with TalkBack after cancellation

### Preconditions

- TalkBack is enabled.
- A website allows file selection.

### Steps

1. Use TalkBack to open the file picker.
2. Cancel file selection.
3. Return to the file input and reopen the picker.
4. Select a file and check that its name is accessible through TalkBack.

### Expected Result

- The file picker can be reopened after cancellation.
- TalkBack can read the name of the selected file.

---
