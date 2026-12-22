# Site Permissions

Applications and websites: [Test Data](../test_data.md).

When verifying a permission prompt for a site with an existing permission decision, reset permissions first through `Site controls` → `Permissions` → `Reset permissions`. For regular prompts, select `Allow while visiting the site` unless the test case specifies another option. For location checks, enable location in Android unless the test case specifies otherwise.

## Allowing and denying microphone access

### Preconditions

- A website that allows recording and playing audio is available.
- Vanadium has microphone permission in Android.

### Steps

1. Open the website and start audio recording.
2. Select `Never allow`.
3. Check whether audio is recorded.
4. Open `Site controls` → `Permissions` → `Reset permissions`.
5. Start recording again and select `Allow while visiting the site`.
6. Record and play audio, then finish recording.
7. Reset site permissions.
8. Repeat recording and playback, selecting `Allow this time`.

### Expected Result

- The microphone is unavailable when `Never allow` is selected.
- Audio is recorded when `Allow while visiting the site` or `Allow this time` is selected.

---

## Disabling camera access for one of two sites

### Preconditions

- Two websites that allow checking camera functionality are available.

### Steps

1. Open both websites in separate tabs.
2. Allow camera access on each website and check the camera preview.
3. Stop camera use on both websites without closing the tabs.
4. On the first website, open `Site controls` → `Permissions` and disable `Camera`.
5. Start the camera again on the first website.
6. Switch to the second website and start the camera.

### Expected Result

- The camera is unavailable on the first website.
- The camera works on the second website.

---

## Revoking microphone permission in Android

### Preconditions

- A website that allows checking microphone functionality is available.

### Steps

1. Open the website, allow microphone access and check audio recording.
2. Stop recording.
3. In Android settings, deny microphone access for Vanadium.
4. Return to the website and start recording again.
5. If a system permission prompt appears, select `Don’t allow`.
6. Check whether audio is recorded.
7. Restore the permission in Android settings.

### Expected Result

- The website cannot use the microphone while the permission is revoked in Android.

---

## Allowing location access after denial

### Preconditions

- A website that can request location is available.
- Vanadium has location permission in Android.

### Steps

1. Open the website and request location.
2. Select `Never allow`.
3. Check whether location is obtained.
4. Open `Site controls` → `Permissions` → `Reset permissions`.
5. Request location again.
6. Select `Allow while visiting the site`.

### Expected Result

- The website does not receive the device location after permission is denied.
- The prompt appears again after resetting permissions.
- The website receives the location after permission is granted.

---

## Precise location access

### Preconditions

- A website that displays coordinates and location accuracy is available, for example, BrowserLeaks Geolocation (see [Test Data](../test_data.md#location)).
- Vanadium has precise location permission in Android.
- The device location is known.

### Steps

1. Open the website and request location.
2. Select `Precise`.
3. Tap `Allow while visiting the site`.
4. Compare the received coordinates with the known device location.

### Expected Result

- The device location is displayed within the available accuracy.

---

## Approximate location access

### Preconditions

- A website that displays coordinates and location accuracy is available, for example, BrowserLeaks Geolocation (see [Test Data](../test_data.md#location)).
- Vanadium has precise location permission in Android.

### Steps

1. Open the website and request location.
2. Select `Precise` and `Allow while visiting the site`.
3. Note the coordinates and location accuracy.
4. Reset site permissions.
5. Request location again.
6. Select `Approximate` and `Allow while visiting the site`.
7. Compare the coordinates and accuracy in both cases without changing the device location.

### Expected Result

- When `Approximate` is selected, the website receives the approximate rather than precise device location.

---

## Location access while visiting the site

### Preconditions

- A website that can request location repeatedly is available.
- Vanadium has location permission in Android.

### Steps

1. Open the website and request location.
2. Select `Allow while visiting the site`.
3. Check the displayed location.
4. Request location again without closing the tab.

### Expected Result

- The website receives the location.
- No permission prompt appears when location is requested again.

---

## One-time location access

### Preconditions

- A website that can request location is available.
- Vanadium has location permission in Android.

### Steps

1. Open the website and request location.
2. Select `Allow this time`.
3. Check the displayed location.

### Expected Result

- The website receives the device location.

---

## Disabling notifications for one of two sites

### Preconditions

- Two websites that can send notifications on demand are available.
- Vanadium notifications are allowed in Android.
- Example websites: [Test Data](../test_data.md#notifications-and-pop-ups).

### Steps

1. Open both websites and allow notifications.
2. Receive a notification from each website.
3. Block notifications in the first site's settings.
4. Clear the previously received notifications.
5. Trigger notifications from both websites again.

### Expected Result

- A new notification is received only from the second website.

---

## Allowing pop-ups for a specific site

### Preconditions

- Two websites that open pop-ups are available.
- Pop-up blocking is enabled in the browser.
- Example websites: [Test Data](../test_data.md#notifications-and-pop-ups).

### Steps

1. Attempt to open a pop-up on the first website.
2. Verify that the pop-up is blocked.
3. In `Settings` → `Site settings` → `Pop-ups and redirects`, allow pop-ups only for the first website.
4. Open the pop-up again.
5. Attempt to open a pop-up on the second website.

### Expected Result

- Pop-ups open only on the first website.

---

## One-time camera access

### Preconditions

- A website that allows checking camera functionality is available.
- Vanadium has camera permission in Android.

### Steps

1. Open the website and start the camera.
2. Select `Allow this time`.
3. Check the camera preview.

### Expected Result

- The camera preview is displayed.

---

## Disabling the camera through Android Quick Settings

### Preconditions

- A website that displays a camera preview is available.

### Steps

1. Open the website and start the camera.
2. Verify that the preview is updating.
3. Open Android Quick Settings and turn off camera access.
4. Return to the website and check the camera preview.
5. Turn on camera access in Android Quick Settings.

### Expected Result

- The website no longer receives new frames after the camera is disabled.

---

## Denying microphone access in the system dialog

### Preconditions

- A website that can record audio is available.
- Vanadium has not been granted microphone permission in Android and can still request it.

### Steps

1. Open the website and start audio recording.
2. Select `Allow while visiting the site`.
3. Select `Don’t allow` in the Android system dialog.
4. Check whether audio is recorded.

### Expected Result

- The Android system prompt appears after access is allowed at the site level.
- The microphone is unavailable to the website after permission is denied.

---

## Allowing and denying location access in Android

### Preconditions

- A website that can request location is available.
- Vanadium has not been granted location permission in Android and can still request it.

### Steps

1. Open the website and request location.
2. Select `Precise` and `Allow while visiting the site`.
3. Select `Don’t allow` in the Android system dialog.
4. Check whether location is obtained.
5. In Android settings, allow Vanadium to access precise location.
6. Return to the website and request location again. Allow access if a site permission prompt appears.
7. Check the displayed location.
8. In Android settings, deny location access for Vanadium again.
9. Return to the website and request location again without granting the system permission.

### Expected Result

- The website does not receive location when Android permission is missing.
- The website receives location when the required permissions are granted.

---

## Disabling and re-enabling notifications in Android

### Preconditions

- Two websites that can send notifications on demand are available.
- Notifications are blocked for the first website and allowed for the second.
- Vanadium notifications are allowed in Android.
- Example websites: [Test Data](../test_data.md#notifications-and-pop-ups).

### Steps

1. Receive a notification from the second website.
2. Disable Vanadium notifications in Android settings.
3. Trigger another notification from the second website.
4. Enable Vanadium notifications in Android settings.
5. Trigger new notifications from both websites.

### Expected Result

- The notification does not appear while Vanadium notifications are disabled.
- After enabling notifications, a new notification is received only from the second website.

---

## Disabling sound for a specific site

### Preconditions

- Two websites that can play audio or video with sound are available.

### Steps

1. Check sound playback on both websites.
2. On the first website, open `Site controls` → `Permissions` and disable `Sound`.
3. Play audio or video on the first website.
4. Play audio or video on the second website.

### Expected Result

- Sound plays only on the second website.

---

## Disabling JavaScript for a specific site

### Preconditions

- Two websites with features that require JavaScript, such as online calculators, are available.

### Steps

1. Check that the selected features work on both websites.
2. In `Settings` → `Site settings` → `JavaScript`, block JavaScript for the first website.
3. Reload both pages.
4. Check the selected features again.

### Expected Result

- Features that require JavaScript do not work on the first website.
- Features on the second website continue to work.

---

## Independent microphone permissions for different sites

### Preconditions

- Two websites that allow checking microphone functionality are available.
- Vanadium has microphone permission in Android.

### Steps

1. Open the first website and allow microphone access.
2. Check audio recording and stop recording.
3. Open the second website in a new tab.
4. Start audio recording and select `Never allow`.
5. Check whether audio is recorded on the second website.
6. Return to the first website and start recording again.

### Expected Result

- The second website requests microphone permission separately.
- The microphone is unavailable on the second website after permission is denied.
- Audio is still recorded on the first website.

---

## Revoking camera permission in Android

### Preconditions

- A website that allows checking camera functionality is available.

### Steps

1. Open the website and allow camera access.
2. Check the camera preview and stop camera use.
3. In Android settings, deny camera access for Vanadium.
4. Return to the website and start the camera again.
5. If a system permission prompt appears, select `Don’t allow`.
6. Check the camera preview.
7. Restore the permission in Android settings.

### Expected Result

- The website cannot use the camera while the permission is revoked in Android.

---

## Denying camera access at the site level

### Preconditions

- A website that allows checking camera functionality is available.
- Vanadium has not been granted camera permission in Android and can still request it.

### Steps

1. Open the website and start the camera.
2. Select `Never allow`.
3. Check whether the Android system prompt appears and whether the camera works.
4. In Android settings, allow Vanadium to access the camera.
5. Return to the website and reset site permissions.
6. Start the camera again and select `Never allow`.
7. Check camera functionality and the camera permission in Android settings.

### Expected Result

- The Android system prompt does not appear when access is denied at the site level.
- The camera is unavailable to the website in both cases.
- The previously granted Android permission does not change.

---

## Separate camera and microphone permissions

### Preconditions

- A website that allows starting the camera and microphone separately is available.
- Vanadium has camera and microphone permissions in Android.

### Steps

1. Open the website and allow camera and microphone access.
2. Open `Site controls` → `Permissions`.
3. Disable `Microphone`.
4. Check the camera preview and audio recording separately.
5. Reset site permissions.
6. Allow microphone access and deny camera access.
7. Check the camera preview and audio recording again.

### Expected Result

- With the microphone disabled, the camera works but audio is not recorded.
- With the camera disabled, the microphone works but no image is received.

---

## Closing a tab while the microphone is in use

### Preconditions

- Other applications and tabs are not using the microphone.

### Steps

1. Open the website and start audio recording.
2. Verify that the system microphone usage indicator is displayed.
3. Open the tab list.
4. Close the tab that is using the microphone.

### Expected Result

- The microphone is no longer in use.
- The system indicator disappears.

---

## Viewing site permissions

### Preconditions

- Two websites with different permissions are available.

### Steps

1. Open the first website.
2. Tap the icon to the left of the address bar and open `Permissions`.
3. Check the website's permissions.
4. Navigate to the second website and repeat the check.
5. Open `Settings` → `Site settings` → `All sites`.
6. Find both websites and check their permissions.

### Expected Result

- Each website's own permissions are displayed.
- Permissions in `All sites` match the permissions in `Site controls`.

---

## Requesting camera and microphone access simultaneously

### Preconditions

- A website that requests camera and microphone access simultaneously is available, for example, WebRTC MediaRecorder (see [Test Data](../test_data.md#permissions)).

### Steps

1. Open the website and start the camera and microphone.
2. Dismiss the permission prompt without selecting any option.
3. Check camera and microphone functionality.
4. Start the camera and microphone again.
5. Select `Allow while visiting the site`.
6. If Android system prompts appear, allow camera and microphone access.
7. Check the camera preview and record audio.

### Expected Result

- The browser displays a combined camera and microphone permission prompt with the options `Allow while visiting the site`, `Allow this time` and `Never allow`.
- The camera and microphone are unavailable after the prompt is dismissed.
- The camera and microphone work after permissions are granted.

---

## Disabling camera access while in use

### Preconditions

- A website that displays a camera preview is available.

### Steps

1. Open the website and allow camera access.
2. Check the camera preview.
3. Open `Site controls` → `Permissions`.
4. Disable `Camera`.
5. Return to the website.
6. Wave your hand in front of the camera and check whether the image changes.

### Expected Result

- `Not allowed` is displayed for the camera.
- No new camera frames are received.

---

## Disabling microphone access while in use

### Preconditions

- A website that can record audio or display the microphone audio level is available.

### Steps

1. Open the website and allow microphone access.
2. Verify that the microphone works.
3. Without stopping microphone use, open `Site controls` → `Permissions`.
4. Disable `Microphone`.
5. Return to the website and say a few words.
6. Check whether audio is received from the microphone.

### Expected Result

- `Not allowed` is displayed for the microphone.
- Audio is no longer received from the microphone.

---

## Playing video after disabling camera and microphone access

### Preconditions

- A website that can record and play video without uploading it to a server is available.

### Steps

1. Open the website and allow camera and microphone access.
2. Record a video with sound.
3. Stop recording.
4. Open `Site controls` → `Permissions`.
5. Disable `Camera` and `Microphone`.
6. Return to the website and play the recorded video.

### Expected Result

- The recorded video plays.
- No new permission prompt appears.
- The camera and microphone are not activated.

---

## Closing a tab while the camera is in use

### Preconditions

- Other applications and tabs are not using the camera.

### Steps

1. Open the website and start the camera.
2. Verify that the system camera usage indicator is displayed.
3. Open the tab list.
4. Close the tab that is using the camera.

### Expected Result

- The camera is no longer in use.
- The system indicator disappears.

---

## Disabling location in Android

### Preconditions

- Vanadium and the website have location permission.

### Steps

1. Open the website and obtain the location.
2. Disable location in Android.
3. Return to the website and request location again.
4. Enable location in Android.
5. Obtain the location on the website again.

### Expected Result

- The website does not receive a new location while location is disabled.
- The website receives the location again after it is enabled.

---

## Resetting permissions for a specific site

### Preconditions

- Two websites with previously granted permissions are available.

### Steps

1. Open the first website.
2. Open `Site controls` → `Permissions`.
3. Tap `Reset permissions`.
4. Repeat the actions that require permissions.
5. Navigate to the second website and open `Permissions`.

### Expected Result

- The first website requests the necessary permissions again.
- The second website's permissions do not change.

---

## Changing global site permissions

### Preconditions

- Websites that request camera, microphone, location or notification access are available.
- Vanadium has the corresponding permission in Android. The selected website has no site-specific allow or deny decision.

### Steps

1. Open `Settings` → `Site settings` and select one of the permissions: `Camera`, `Microphone`, `Location` or `Notifications`.
2. Block access requests from websites.
3. Open a website, request the corresponding access and check whether a prompt appears.
4. Return to `Site settings` and change the setting to `Ask first`.
5. Repeat the action on a website with no saved allow or deny decision.
6. Restore the original setting.
7. Repeat the check for the other listed permissions.

### Expected Result

- With the global block enabled, the website does not gain access and no site permission prompt is displayed.
- With `Ask first` selected, a site permission prompt appears when the action is performed.

---

## Automatically remove permissions setting persistence

### Steps

1. Open `Settings` → `Site settings`.
2. Change the state of `Automatically remove permissions`.
3. Restart Vanadium and check the toggle state.
4. Restore the original toggle state.

### Expected Result

- The selected state is preserved after restarting.
