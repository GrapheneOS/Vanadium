# Files and Media

Applications and websites: [Test Data](../test_data.md).

## Downloading and opening a file

### Steps

1. Open a website and download a file, for example an image.
2. Wait for the `File downloaded` message and tap `Open`.
3. Return to Vanadium, open `Downloads` and open the file again.

### Expected Result

- The download completion message appears. The downloaded file opens in both cases, and its content matches the selected file.

---

## Canceling and restarting a file download

### Preconditions

- A file takes long enough to download to allow cancellation.

### Steps

1. Start downloading the file.
2. Open `Downloads` and tap the cancel icon (×) next to the active download.
3. Download the same file again and open it.

### Expected Result

- The canceled download is not shown as completed. The downloaded file opens after retrying.

---

## Pausing and resuming a file download

### Preconditions

- A file takes long enough to download to allow pausing.

### Steps

1. Start downloading the file and open `Downloads`.
2. Tap the pause icon next to the active download.
3. Check download progress, then resume the download.
4. Wait for completion and open the file.

### Expected Result

- The download does not progress while paused. After resuming, the file downloads and opens.

---

## Downloading the same file again

### Steps

1. Download a file from a website.
2. Start downloading the same file again.
3. In the `Download file again?` dialog, check the suggested file name and tap `Download`.
4. Open `Downloads` and both files. Check their names in Files.

### Expected Result

- An available name is suggested for the second file, for example by appending (1). Both files are saved separately and open.

---

## Canceling a repeated file download

### Steps

1. Download a file from a website.
2. Start downloading the same file again.
3. In the `Download file again?` dialog, tap `Cancel`.
4. Open `Downloads` and the previously downloaded file.

### Expected Result

- The second file is not downloaded. The previously downloaded file remains accessible and opens.

---

## Downloading multiple files simultaneously

### Preconditions

- Two files can be opened on the device and take long enough to download simultaneously.

### Steps

1. Start downloading the first file.
2. Before it finishes, start downloading the second.
3. Open `Downloads` and check the progress of both downloads.
4. Wait for completion and open both files.

### Expected Result

- Both active downloads are displayed in Downloads. Both files download and open.

---

## Canceling one of two downloads

### Preconditions

- Two downloads are in progress.

### Steps

1. Open `Downloads`.
2. Tap the cancel icon (×) next to one of the two active downloads.
3. Wait for the second download to finish and open the downloaded file.

### Expected Result

- The canceled download is not completed. The second continues, and its downloaded file opens.

---

## Downloading a file with the browser in the background

### Preconditions

- A file takes long enough to download to allow sending the browser to the background.

### Steps

1. Start downloading the file.
2. Send Vanadium to the background.
3. Return to the browser and check the status in `Downloads`.
4. Open the file after the download finishes.

### Expected Result

- Sending the browser to the background does not cancel the download. The file opens after completion.

---

## Saving a file with non-Latin characters in its name

### Preconditions

- `Ask where to save files` is enabled.

### Steps

1. Start downloading a file that can be opened on the device, for example an image.
2. In the `Choose where to download` dialog, change the file name without changing its extension, for example to `фотография.jpg`.
3. Tap `Download`.
4. Check the name in Downloads and Files, then open the file.

### Expected Result

- The file is saved with the entered name. The characters are displayed correctly and the content opens.

---

## Opening a file without a compatible app

### Preconditions

- A downloaded file has no compatible app installed on the device to open it.

### Steps

1. Open `Downloads` and tap the file.
2. Return to the download list and open a file in a supported format.

### Expected Result

- The first file does not open but remains in the list. The other file opens.

---

## Confirming and canceling a download in the save location dialog

### Steps

1. Open `Settings` → `Downloads` and enable `Ask where to save files`.
2. Start downloading a file. In the `Choose where to download` dialog, tap `Cancel`.
3. Open `Downloads` and verify that the file was not downloaded.
4. Start downloading the file again.
5. Check the file name and destination folder, then tap `Download`.
6. Open the downloaded file from `Downloads`.
7. Restore the original setting.

### Expected Result

- After cancellation, the file is not downloaded. After confirmation, the file is saved with the specified name in the specified folder and opens.

---

## Downloading without a save location prompt

### Steps

1. Open `Settings` → `Downloads` and disable `Ask where to save files`.
2. Download a file that has not been downloaded before.
3. Enable `Ask where to save files` and start downloading another file that is not yet on the device.
4. In the `Choose where to download` dialog, select `Don't show again` and tap `Download`.
5. Start downloading another file that is not yet on the device.
6. Restore the original setting.

### Expected Result

- When the setting is disabled, the save location dialog does not appear. When enabled, it appears. After selecting Don't show again, the dialog does not appear on the next download.

---

## Filters in Downloads

### Preconditions

- Downloads contains videos, images, saved web pages and other file types.

### Steps

1. Open `Downloads`.
2. Select the filters for videos, images, pages and other files one by one.
3. Return to the view showing all downloads.

### Expected Result

- Each filter shows only matching entries. All entries are visible when showing all downloads.

---

## Searching downloaded files

### Preconditions

- Downloads contains several files with different names.

### Steps

1. Open `Downloads` and tap the search icon.
2. Enter part of the name of one of the files.
3. Open the file found, go back and clear the search.

### Expected Result

- Files matching the query are displayed. The file found opens. All downloads are displayed again after clearing the search.

---

## Deleting a downloaded file through Files

### Preconditions

- A file has been downloaded in Vanadium.

### Steps

1. Open Files and delete the downloaded file.
2. Return to Vanadium and open `Downloads`.

### Expected Result

- The deleted file is no longer displayed in Downloads.

---

## Deleting a downloaded file through Downloads

### Preconditions

- Downloads contains several downloaded files.

### Steps

1. Open `Downloads` and delete one downloaded file.
2. Check the download list and the folder where the file was saved.
3. Open another downloaded file.

### Expected Result

- The deleted file is absent from Downloads and Files. Other files remain accessible.

---

## Downloading a file with Download link

### Preconditions

- A website contains a link to a file that can be opened on the device.

### Steps

1. Touch and hold the file link.
2. Select `Download link` and complete the download.
3. Open the downloaded file from `Downloads`.

### Expected Result

- The linked file is downloaded, not the current web page. The file opens.

---

## Automatic downloads setting

### Steps

1. Open `Settings` → `Site settings` → `Automatic downloads`.
2. Change the setting, return to Site settings and reopen Automatic downloads.
3. Select the opposite setting, reopen it and check its state.
4. Restore the original setting.

### Expected Result

- The selected setting is preserved in both cases.

---

## Opening a saved page offline

### Steps

1. Open a website and tap the download icon in the browser menu.
2. After saving the page, disconnect the device from the internet.
3. Open the saved page from `Downloads`.
4. Tap the `Offline` label in the address bar.
5. Restore the internet connection.

### Expected Result

- The saved page opens without an internet connection. The Offline label is displayed in the address bar. Tapping it displays information about the saved copy.

---

## Switching from a saved page to its online version

### Preconditions

- A web page has been saved.

### Steps

1. Disconnect from the internet and open the saved page from `Downloads`.
2. Restore the internet connection.
3. In the `Viewing an offline copy of this page` message, tap `Reload`.

### Expected Result

- The online version of the same page opens. The Offline label disappears.

---

## Deleting a saved page

### Preconditions

- Downloads contains a saved page and a regular downloaded file.

### Steps

1. Open `Downloads` and delete the saved page.
2. Check the download list.
3. Open the downloaded file.

### Expected Result

- The saved page is deleted. The downloaded file remains accessible and opens.

---

## Selecting a file to upload to a website

### Preconditions

- A website allows attaching a file and viewing it after upload. A file has spaces in its name.

### Steps

1. Open the file picker on the site and close it without selecting a file.
2. Verify that no file is attached.
3. Reopen the file picker and select the file with spaces in its name.
4. Upload the file to the site.

### Expected Result

- No file is selected after cancellation. After upload, the selected file is displayed on the site with the correct name.

---

## Canceling a change to the selected file

### Preconditions

- A website allows attaching a file and reopening the file picker before submission.

### Steps

1. Attach a file.
2. Reopen the file picker and close it without selecting another file.

### Expected Result

- The previously selected file remains attached. No other file is added.

---

## Selecting a file with the same name in different folders

### Preconditions

- Two images with the same name but different content are stored in different folders. A website allows uploading an image and viewing the result.

### Steps

1. Open the file picker on the site.
2. Navigate to one of the folders and select the image.
3. Upload the image and check it.

### Expected Result

- The website displays the image from the selected folder, not the image with the same name from the other folder.

---

## Uploading multiple files to a website

### Preconditions

- A website allows uploading multiple files at once and viewing the result.

### Steps

1. Open the file picker.
2. Select multiple files and upload them to the site.

### Expected Result

- All selected files are displayed on the site.

---

## Manually opening a downloaded PDF

### Preconditions

- A multi-page PDF is available, for example the Mozilla PDF.js sample (see [Test Data](../test_data.md#downloads-and-pdf)).

### Steps

1. Open `Settings` → `Downloads` and disable `Automatically open PDFs`.
2. Open the PDF link and download it.
3. In the `File downloaded` message, tap `Open`.
4. If prompted to choose an app, select PDF Viewer. Check navigation between pages.
5. Return to Vanadium, open `Downloads` and open the PDF again.
6. Restore the original setting.

### Expected Result

- The PDF does not open automatically. Tapping Open and opening the file from Downloads both open the selected document in PDF Viewer. The original web page remains open when returning to Vanadium.

---

## Automatically opening a PDF

### Preconditions

- A link to a PDF that has not been downloaded before is available.

### Steps

1. Open `Settings` → `Downloads` and enable `Automatically open PDFs`.
2. Open the PDF link and confirm the download if a dialog appears.
3. Wait for the document to open automatically in PDF Viewer.
4. Return to Vanadium and check that the file is present in `Downloads`.
5. Restore the original setting.

### Expected Result

- After downloading, the PDF opens automatically in PDF Viewer without tapping Open. The intended document opens. After returning, the file is accessible in Downloads and the original page remains open.

---

## Opening an image in a new tab

### Steps

1. Open a website with an image.
2. Touch and hold the image.
3. Select `Open image in new tab`.
4. Switch to the new tab and return to the original tab.

### Expected Result

- The selected image is open in the new tab. The original page remains open.

---

## Previewing an image

### Steps

1. Open a website with an image.
2. Touch and hold the image and select `Preview image`.
3. Close the preview using the × icon.
4. Verify that no new tab was created.
5. Reopen the preview and tap the icon to open the image in a new tab.

### Expected Result

- The preview shows the selected image over the original page. Closing the preview does not create a tab. Opening the image from the preview displays the same image in a new tab.

---

## Copying an image

### Preconditions

- An app supports pasting images, for example a messaging app.

### Steps

1. Touch and hold an image on a website.
2. Select `Copy image`.
3. Paste the image into another app without sending it.

### Expected Result

- The selected image is pasted, not a text link.

---

## Downloading an image

### Preconditions

- A regular image and an animated GIF are available on one or more websites.

### Steps

1. Touch and hold the regular image.
2. Select `Download image` and download the image.
3. Open it from `Downloads`.
4. Repeat for the animated GIF and open it in an app that supports GIFs.

### Expected Result

- The selected images are downloaded, not the web page. The regular image opens, and the GIF plays with animation.

---

## Sharing an image

### Preconditions

- An app allows viewing an attached image without sending it.

### Steps

1. Touch and hold an image on a website.
2. Select `Share image`, check the image and link in the `Sharing image` menu, then close the menu.
3. Select `Share image` again and choose the desired app.
4. Check the attached image and return to Vanadium without sending it.

### Expected Result

- The Sharing image menu displays the selected image and its link. The same image is shared with the selected app, along with the corresponding link if the app accepts links. The original page remains open.

---

## Video controls and full-screen mode

### Preconditions

- A website has a video that supports seeking and full-screen mode.

### Steps

1. Play the video and pause it.
2. Resume playback and seek through the video.
3. Enter full-screen mode, then exit it.

### Expected Result

- The video plays, pauses and supports seeking. Playback does not restart when entering or leaving full-screen mode.

---

## Muting and unmuting video

### Preconditions

- A website has a video with audio and a mute control in the player.

### Steps

1. Play the video.
2. Mute the audio in the player.
3. Unmute the audio.

### Expected Result

- The video continues playing. Audio is muted and unmuted.

---

## Recording and downloading a video on a website

### Preconditions

- A website allows recording video with audio from the camera, viewing the recording and downloading it without uploading it.

### Steps

1. Open the site and grant access to the camera and microphone.
2. Record a video, speak a few words and stop recording.
3. Play the recording on the site.
4. Download the video and open it from `Downloads`.

### Expected Result

- The video plays on the site and after download. Video and audio match the recording.
