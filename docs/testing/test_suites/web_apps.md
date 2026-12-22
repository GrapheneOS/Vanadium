# Shortcuts and Web Apps

Applications and websites: [Test Data](../test_data.md).

Test creating a regular shortcut and installing a web app separately. For installation, use a website that offers web app installation, not just shortcut creation.

## Adding a website shortcut to the home screen

### Preconditions

- A website is available for which a regular shortcut can be created.

### Steps

1. Open the website in Vanadium.
2. Open the menu and select `Install and create shortcut`.
3. Select the option to create a shortcut.
4. Confirm adding it to the home screen.
5. Go to the home screen and tap the shortcut.

### Expected Result

- The website shortcut appears on the home screen.
- Tapping the shortcut opens the correct page in Vanadium.

---

## Canceling website shortcut creation

### Preconditions

- A website is available for which a shortcut can be created.

### Steps

1. Open the website and start creating a shortcut from the Vanadium menu.
2. Cancel before adding the shortcut.
3. Check the home screen and return to Vanadium.

### Expected Result

- No new shortcut appears.
- The original page remains open in Vanadium.

---

## Removing a website shortcut from the home screen

### Preconditions

- A website shortcut is present on the home screen.
- The website is saved in `Bookmarks`.

### Steps

1. Remove the shortcut from the home screen.
2. Open Vanadium.
3. Open the website using `Bookmarks`.

### Expected Result

- The shortcut is removed.
- The bookmark remains saved and opens the correct page.

---

## Installing and launching a web app

### Preconditions

- A website that supports web app installation is available.

### Steps

1. Open the website in Vanadium.
2. Select `Install and create shortcut` from the menu.
3. Select the web app installation option and complete the installation.
4. Launch the installed web app from the home screen or the app list.

### Expected Result

- The web app is available to launch.
- The start page of the installed web app opens.

---

## Uninstalling a web app without deleting its bookmark

### Preconditions

- A web app is installed.
- Its website is saved separately in `Bookmarks`.

### Steps

1. Uninstall the web app using an available method in Android.
2. Open Vanadium and go to `Bookmarks`.
3. Open the website bookmark.

### Expected Result

- The web app is uninstalled.
- The bookmark remains saved and opens the website.

---
