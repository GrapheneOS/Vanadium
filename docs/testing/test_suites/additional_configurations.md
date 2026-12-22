# Additional Configurations

Applications and websites: [Test Data](../test_data.md).

Run these checks when the relevant device feature or configuration is available. The GrapheneOS update is an additional check and is not part of the mandatory quick regression.

## Using Vanadium in split-screen mode

### Preconditions

- Split-screen mode is available on the device.

### Steps

1. Open a website in Vanadium.
2. Open Vanadium in split-screen mode with another app.
3. Resize the Vanadium area using the divider.
4. Open another page, switch between tabs and open the browser menu.
5. Exit split-screen mode.

### Expected Result

- Web pages, the address bar, tabs and the menu remain accessible when the browser area is resized.
- Open tabs remain accessible after leaving split-screen mode.

---

## Opening a link in another Vanadium window

### Preconditions

- Open in new window is available in the link menu.

### Steps

1. Open a page containing a link.
2. Touch and hold the link.
3. Select Open in new window.
4. Follow another link in the new window.
5. Return to the original window.

### Expected Result

- The link opens in a separate Vanadium window.
- Navigation in the new window does not change the page in the original window.

---

## Moving a tab between Vanadium windows

### Preconditions

- Two Vanadium windows are open.
- The original window contains another tab in addition to the tab being moved.
- Move to other window is available in the tab menu.

### Steps

1. Open the tab to move.
2. Select Move to other window from the menu.
3. Check the tab list in both windows.

### Expected Result

- The moved tab opens in the other window and is removed from the original window.
- All other tabs in both windows remain in place.

---

**Additional checks when updating GrapheneOS**

## Vanadium Browser and WebView after a GrapheneOS update

### Preconditions

- A supported GrapheneOS update is available.

### Steps

1. Before updating, check the versions of Vanadium Browser and Vanadium System WebView.
2. Save a bookmark in Vanadium and open a page in an app that uses WebView.
3. Update GrapheneOS.
4. Check the Browser and WebView versions and the selected WebView provider.
5. Open the bookmark and navigate to another page in the browser.
6. Open a page in the same WebView app and follow a link.

### Expected Result

- Browser and WebView work after the system update.
- The bookmark is preserved and opens.
- The versions match the installed update, and the current Vanadium System WebView is selected.

---

## Bookmark preservation across profiles after a GrapheneOS update

### Preconditions

- A supported GrapheneOS update is available.
- The owner profile and an additional profile are available.

### Steps

1. Save different bookmarks in both profiles.
2. Update GrapheneOS.
3. Open Bookmarks in each profile and check the saved bookmarks.

### Expected Result

- Bookmarks are preserved in their respective profiles.
- Data from different profiles remains separate.

---
