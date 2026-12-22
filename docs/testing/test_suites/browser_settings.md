# Browser Settings

Applications and websites: [Test Data](../test_data.md).

Restore the original settings after testing. Only use tabs that can be safely closed when testing tab changes or removal. Check the browser UI appearance separately from the appearance of websites.

## Changing the address bar position

### Steps

1. Open any website.
2. Open `Settings` → `Address bar` and select `Bottom`.
3. Return to the page, enter another address and open the site.
4. Select `Top` in `Address bar` settings.
5. Return to the page, enter an address and open the site.
6. Close Vanadium from the recent apps screen and reopen it.
7. Check the address bar position.

### Expected Result

- The address bar moves to the top or bottom according to the setting.
- Address entry works in both positions.
- The selected position is preserved after reopening the browser.

---

## Changing the homepage

### Steps

1. Open `Settings` → `Homepage` and enable it.
2. Select `Enter custom web address` and enter a website address.
3. Return to the browser and tap `Home`.
4. In `Settings` → `Homepage`, select `Vanadium’s homepage`.
5. Return to the browser and tap `Home` again.

### Expected Result

- With a custom address selected, the `Home` button opens the specified website.
- After selecting `Vanadium’s homepage`, the default homepage opens.

---

## Enabling and disabling the Home button

### Steps

1. Open `Settings` → `Homepage` and disable it.
2. Check whether the homepage selection is available.
3. Return to a website and check the `Home` button.
4. Enable `Homepage`, check whether the homepage selection is available and return to the website.

### Expected Result

- With `Homepage` disabled, the homepage selection is unavailable and the `Home` button is hidden.
- With `Homepage` enabled, the homepage selection and `Home` button are available again.

---

## Changing the browser theme

### Steps

1. Open `Settings` → `Appearance` → `Theme`.
2. Select `Light`.
3. Return to the page, open the browser menu and settings.
4. Repeat the steps with `Dark` selected.

### Expected Result

- The browser UI uses the selected theme.
- The menu and settings are available in both themes.

---

## Following the Android system theme

### Steps

1. In `Settings` → `Appearance` → `Theme`, select `System default`.
2. Enable the dark theme in Android settings.
3. Return to Vanadium and open the browser menu.
4. Switch Android to the light theme and open the Vanadium menu again.

### Expected Result

- The Vanadium UI follows the Android theme in both directions.

---

## Searching settings

### Steps

1. Open `Settings`.
2. Find `Address bar` using `Search settings` and open the result.
3. Return to the settings search.
4. Enter `ad` and select `Ads` in the search results.
5. Check the screen that opens and the highlighted item.
6. Return to the search and enter a query that does not match any setting.

### Expected Result

- Selecting `Address bar` opens the address bar position setting.
- Selecting `Ads` opens `Site settings` with `Ads` highlighted.
- No results are displayed for a query with no matches.

---

## Opening system notification settings

### Steps

1. Open `Settings` → `Notifications`.
2. Verify that the Android notification settings for Vanadium open.
3. Go back.

### Expected Result

- Android notification settings for Vanadium open with the `All Vanadium notifications` toggle.
- Returning takes the user back to browser settings.

---

## Closing tabs with Close tabs on exit enabled

### Preconditions

- One Vanadium window is open. No open tabs need to be kept.

### Steps

1. Open `Settings` → `Privacy and security`.
2. Enable `Close tabs on exit`.
3. Open several regular tabs.
4. Close Vanadium from the recent apps screen.
5. Reopen Vanadium and check the tab list.

### Expected Result

- Previously open regular tabs are not restored after the session ends.

---

## Changing the interval for moving tabs to Inactive

### Steps

1. Open `Settings` → `Tabs and tab groups` → `Move to inactive section`.
2. Check the available options: `Never`, `After 7 days inactive`, `After 14 days inactive` and `After 21 days inactive`.
3. Select a different interval.
4. Return to `Tabs and tab groups` and check the displayed value.
5. Reopen `Move to inactive section` and check the selected option.
6. Select `Never` and reopen the setting.

### Expected Result

- The selected interval is displayed in `Tabs and tab groups` and remains selected when reopening the setting.
- The `Never` option is also preserved.

---

## Changing the Toolbar shortcut action

### Preconditions

- The `Share this page` and `New tab` options are available in the current window.

### Steps

1. Open a website.
2. Open `Settings` → `Appearance` → `Toolbar shortcut` and enable the setting.
3. Select `Share this page`.
4. Return to the website and tap the button on the browser toolbar.
5. Close the `Share` menu.
6. In `Settings` → `Appearance` → `Toolbar shortcut`, select `New tab`.
7. Return to the website and tap the button on the browser toolbar.

### Expected Result

- With `Share this page` selected, the Android share sheet opens for the link.
- With `New tab` selected, the button opens a new tab.

---

## Displaying site shortcuts on the new tab page

### Preconditions

- Site shortcuts are displayed on the new tab page.

### Steps

1. Open a new tab.
2. Select `Customize new tab page` from the menu.
3. Disable `My shortcuts` and return to the new tab page.
4. Enable `My shortcuts` again.
5. Open one of the previously displayed shortcuts.

### Expected Result

- Shortcuts are hidden when the setting is disabled.
- Once enabled again, shortcuts are available and open their respective websites.

---

## Managing new tab page cards

### Steps

1. Open a new tab.
2. Select `Customize new tab page` → `New tab page cards` from the menu.
3. Turn off the main toggle.
4. Check whether settings for individual cards are available.
5. Turn the toggle on and check again.

### Expected Result

- Individual card settings are unavailable when the main toggle is off.
- They are available again when the toggle is on.

---

## Changing the address bar position by long-pressing

### Steps

1. Open a website.
2. Touch and hold the address bar.
3. Select the option to move the address bar up or down, depending on its current position.
4. Open `Settings` → `Address bar`.

### Expected Result

- The address bar moves to the opposite side.
- The corresponding position is selected in `Settings` → `Address bar`.

---

## Enabling and disabling Toolbar shortcut

### Steps

1. Open a website.
2. Open `Settings` → `Appearance` → `Toolbar shortcut`, enable it and select `Share this page`.
3. Disable `Toolbar shortcut` and return to the website.
4. Enable `Toolbar shortcut` again and return to the website.
5. Tap the displayed button.

### Expected Result

- The selected button is hidden when the setting is disabled.
- When enabled again, the button is available and opens the `Share` menu.

---

## Preserving inactive tab settings

### Steps

1. Open `Settings` → `Tabs and tab groups` → `Move to inactive section`.
2. Select any interval other than `Never`.
3. Change the state of `Archive duplicate tabs` and `Automatically close inactive items`.
4. Leave the section and reopen it.
5. Check the state of both toggles.
6. Change both toggles again and repeat the check.

### Expected Result

- The state of both toggles is preserved when the section is reopened.
