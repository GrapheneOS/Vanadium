# Vanadium Controls

Applications and websites: [Test Data](../test_data.md).

## JavaScript functionality with JIT disabled

### Preconditions

- The JavaScript and JavaScript JIT settings have not been changed.
- A website that requires JavaScript, such as an online calculator, is available.

### Steps

1. Open `Settings` → `Site settings`.
2. Check the status of `JavaScript` and `JavaScript JIT`.
3. Open the website and use the calculator.

### Expected Result

- `JavaScript` is allowed.
- `JavaScript JIT` is disabled by default.
- The calculator works.

---

## Enabling JavaScript JIT for a specific site

### Steps

1. Open two different websites.
2. On the first website, open `Site controls` → `Permissions`.
3. Enable `JavaScript JIT`.
4. Reload both websites and check their permissions.
5. Restart Vanadium.
6. Reopen both websites and check their permissions.

### Expected Result

- `JavaScript JIT` remains enabled on the first website.
- The setting for the second website does not change.

---

## Resetting the JavaScript JIT permission for a specific site

### Preconditions

- JavaScript JIT is disabled in `Settings` → `Site settings`.
- `JavaScript JIT` is enabled for a specific website.

### Steps

1. Open the website.
2. Open `Site controls` → `Permissions`.
3. Tap `Reset permissions`.
4. Reopen the website and check the status of `JavaScript JIT`.

### Expected Result

- `JavaScript JIT` returns to the global setting and remains disabled.

---

## Disabling ad blocking for a specific site

### Preconditions

- Two websites with ads that Vanadium blocks are available.

### Steps

1. Open both websites and check whether ads are displayed.
2. On the first website, open `Site controls` → `Permissions`.
3. Enable `Ads`.
4. Reload both websites.
5. Disable `Ads` for the first website and reload the page again.

### Expected Result

- Previously blocked ads can be displayed on the first website after enabling `Ads`.
- Ads continue to be blocked on the second website.
- Ads are blocked again after disabling `Ads`.

---

## WebRTC setting persistence

### Steps

1. Open `WebRTC IP handling policy` in Vanadium settings.
2. Select a different option.
3. Restart Vanadium.
4. Open the setting again.
5. Restore the original value.

### Expected Result

- The selected value is preserved after restarting.

---

## Canceling and confirming autofill

### Preconditions

- An autofill application is configured.
- Sign-in credentials for a website are saved.

### Steps

1. Open the website's sign-in page.
2. Tap the username field.
3. Cancel the selection of saved credentials.
4. Open the list of saved credentials again.
5. Select an account.
6. Check the populated fields.

### Expected Result

- The fields remain empty after cancellation.
- After selecting an account, the fields contain the corresponding credentials.

---

## Signing in with a passkey

### Preconditions

- A website that supports passkey sign-in is available.
- A passkey has been created and saved for the website.
- Example websites: [Test Data](../test_data.md#autofill-and-passkeys).

### Steps

1. Open the website's sign-in page.
2. Select passkey sign-in.
3. Close the system dialog without confirming.
4. Select passkey sign-in again.
5. Confirm sign-in.

### Expected Result

- The user is not signed in after cancellation.
- The user is signed in to their account after confirming.

---

## Ad blocking in regular mode and Incognito

### Preconditions

- A website on which Vanadium blocks ads is available.

### Steps

1. Open the website in a regular tab.
2. Verify that `Ads` is disabled.
3. Check whether ads are displayed.
4. Open the same website in Incognito.
5. Check the status of `Ads` and whether ads are displayed.

### Expected Result

- Ad blocking works in both modes when `Ads` is disabled.

---

## Ad blocking setting persistence across different sites

### Preconditions

- Two websites for which the `Ads` permission can be changed are available.

### Steps

1. Open both websites.
2. Enable `Ads` for both websites.
3. Disable `Ads` only for the second website.
4. Reload both pages.
5. Restart Vanadium.
6. Reopen both websites and check the status of `Ads`.

### Expected Result

- `Ads` remains enabled on the first website.
- `Ads` remains disabled on the second website.
- The website settings are preserved independently.

---

## Ad blocking after opening a site in a new tab

### Preconditions

- A website on which Vanadium blocks ads is available.

### Steps

1. Open the website and check ad blocking.
2. Open the same website in a new tab.
3. Reload the page.

### Expected Result

- Ads continue to be blocked after opening a new tab and reloading the page.

---

## Disabling JavaScript JIT with multiple tabs of the same site open

### Preconditions

- `JavaScript JIT` is enabled for the website.

### Steps

1. Open the website in two tabs.
2. In the first tab, open `Site controls` → `Permissions`.
3. Disable `JavaScript JIT`.
4. Reload both tabs.
5. Open the same website in a new tab.
6. Check the status of `JavaScript JIT` in all tabs.

### Expected Result

- `JavaScript JIT` is disabled in all tabs of the website after reloading or reopening it.

---

## Configuring motion sensor access

### Preconditions

- A website with `Motion sensors` displayed in its permissions is available.
- The global Motion sensors setting and the website's Motion sensors permission have not been changed.

### Steps

1. Open the website.
2. Open `Site controls` → `Permissions` and check the status of `Motion sensors`.
3. Enable `Motion sensors`.
4. Reload the page and check the permission status.
5. Disable `Motion sensors`.

### Expected Result

- `Motion sensors` is disabled by default.
- The permission remains enabled after reloading the page.
- The permission can be disabled again.

---

## Selecting an account for autofill

### Preconditions

- The autofill application has multiple accounts saved for one website.

### Steps

1. Open the website's sign-in page.
2. Tap the username field.
3. Select any account other than the first one in the list.
4. Check the populated fields.

### Expected Result

- The fields contain the credentials of the selected account.

---

## Resetting the Ads permission for a site

### Preconditions

- Ad blocking is enabled in the global browser settings.
- Ads are allowed for a specific website.

### Steps

1. Open the website.
2. Open `Site controls` → `Permissions`.
3. Tap `Reset permissions`.
4. Reload the page.
5. Restart Vanadium.
6. Reopen the website and check the status of `Ads`.

### Expected Result

- `Ads` returns to the default setting.
- The permission to display ads is not restored after restarting.

---

## Blocking JavaScript while JIT is enabled

### Preconditions

- A website that requires JavaScript, such as an online calculator, is available.

### Steps

1. Allow `JavaScript JIT` for the website.
2. In `Settings` → `Site settings` → `JavaScript`, block JavaScript for this website.
3. Reload the page.
4. Check whether the calculator works.
5. Allow JavaScript again.
6. Reload the page and check whether the calculator works.

### Expected Result

- The calculator does not work while JavaScript is blocked, even with `JavaScript JIT` enabled.
- The calculator works after allowing JavaScript.

---

## Autofill after switching between applications

### Preconditions

- An autofill application is configured.
- Sign-in credentials for a website are saved.

### Steps

1. Open the website's sign-in page.
2. Open the list of saved accounts.
3. Switch to another application.
4. Return to Vanadium.
5. Reopen the list if it has closed.
6. Select an account and check the form fields.

### Expected Result

- Credentials are not filled in before an account is selected.
- Autofill populates the corresponding fields in the original form.

---

## Playing regular video with protected content blocked

### Preconditions

- A website with video that does not require DRM is available.

### Steps

1. Open the website.
2. Open `Site controls` → `Permissions`.
3. Disable `Protected content`.
4. Play the video.
5. Navigate to another page.
6. Return to the website and play the video again.

### Expected Result

- Regular video plays while `Protected content` is disabled.

---

## Ad blocking setting persistence after changing the browser language

### Preconditions

- `Ads` is enabled for one website and disabled for another.

### Steps

1. Change the browser language.
2. Open both websites.
3. Check the status of `Ads` for each website.
4. Restore the original browser language.

### Expected Result

- The ad blocking settings for both websites are preserved after the browser language is changed.

---

## Changing the global Ads setting

### Preconditions

- A website with ads that Vanadium blocks is available. There is no site-specific Ads permission for the website.

### Steps

1. Open `Settings` → `Site settings` → `Ads` and enable ad blocking.
2. Open the website and check whether ads are displayed.
3. Return to `Ads` and allow ads.
4. Reload the page and check whether ads are displayed.
5. Enable ad blocking again and reload the page.
6. Restore the original global setting.

### Expected Result

- Previously blocked ads are not displayed while ad blocking is enabled.
- Previously blocked ads can be displayed when `Ads` is allowed. They are blocked again after re-enabling ad blocking.
