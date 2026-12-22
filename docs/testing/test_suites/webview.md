# Vanadium WebView

Applications and websites: [Test Data](../test_data.md).

Run these checks in apps where web content opens within WebView, not in Vanadium Browser or a Custom Tab. The Wikipedia app can be used to check navigation to the browser.

## Selecting Vanadium System WebView and navigating

### Preconditions

- An app can display web pages and follow links within WebView.

### Steps

1. In Android settings, open `Developer options` → `WebView implementation`.
2. Verify that `Vanadium System WebView` is selected.
3. Open a web page within the app.
4. Follow an internal link to another page.
5. Return to the previous page.

### Expected Result

- Vanadium System WebView is selected.
- Both pages open within the app without launching the browser or a Custom Tab.
- Going back opens the previous page.

---

## Opening a page from WebView in a regular tab and Incognito

### Preconditions

- A WebView app can open a page in the browser, for example Wikipedia.
- Vanadium is the default browser.

### Steps

1. In Vanadium, open `Settings` → `Privacy and security` and disable `Open external links in incognito`.
2. Open a page within the app.
3. Open the page in the browser (in Wikipedia, select `View article in browser`).
4. Verify that the page opened in a regular Vanadium tab and return to the app.
5. In Vanadium, enable `Open external links in incognito`.
6. Return to the app and open the same page in the browser again.
7. Open the Incognito tab list and verify that the page is present.
8. Return to the app.
9. Restore the original setting.

### Expected Result

- When the setting is disabled, the page opens in a regular Vanadium tab.
- When the setting is enabled, the page opens in an Incognito tab.
- The correct page opens in both cases.
- The original page in the app remains accessible after returning to it.

---

## Returning to an app with an open WebView

### Steps

1. Open a web page within the app.
2. Send the app to the background.
3. Return to the app.
4. Navigate to another page and go back.

### Expected Result

- The open page remains accessible after returning.
- Navigation within WebView works.

---

## Restoring internet connectivity in WebView

### Steps

1. Open a web page within the app.
2. Disconnect from the internet.
3. Follow a link to a previously unvisited page that requires an internet connection.
4. Restore the internet connection and reopen the page.

### Expected Result

- Without an internet connection, the new page does not load and the app remains accessible.
- The page opens after the connection is restored.

---
