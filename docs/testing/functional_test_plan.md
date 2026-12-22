# Vanadium - Functional Test Plan

## 1. Overview

This plan describes the Vanadium functionality and integrations with Android and third-party applications to be tested.

The general approach, types of testing and exit criteria are described in the [Master Test Plan](master_test_plan.md).

### Components

- Vanadium Browser - a standalone web browser.
- Custom Tabs - browser tabs opened from other applications.
- Vanadium WebView - web content displayed within applications that use Android WebView.

## 2. Functional Coverage

| Test Suite | Functional Coverage |
| --- | --- |
| [Launch and Navigation](test_suites/launch_navigation.md) | First and subsequent launches, page loading, URL entry, address bar searches and suggestions, links, redirects, back and forward navigation, reloads, stopping loading, find in page, page zoom, Desktop site, Reading mode and link previews. Changing page content on the server is an additional check. |
| [Tabs, History and Bookmarks](test_suites/tabs_bookmarks.md) | Opening, switching, pinning, closing and restoring tabs, tab groups, inactive tabs, history, bookmarks and folders, Reading list, bookmark import and export, compatibility with other browsers, large and corrupted files, folder structure and handling repeated imports (Investigation). |
| [Incognito, Site Data and Profiles](test_suites/privacy.md) | Regular and Incognito sessions, isolation of sites and user profiles, cookies, cache, local storage, history, allowing and blocking site data storage, selective deletion of browsing data and tabs using Delete browsing data, access to manually saved bookmarks and downloaded files after closing Incognito, data isolation between browsers, and protection of Incognito content in screenshots and screen recordings. |
| [Site Permissions](test_suites/site_permissions.md) | Camera, microphone, location, notifications, sound, pop-ups and JavaScript. Granting, denying, revoking and resetting permissions, one-time permissions and permissions granted while visiting a site, precise and approximate location, isolation of permissions between sites and interaction with Android permissions, global site permissions and persistence of the automatic permission removal setting. |
| [Vanadium Controls](test_suites/vanadium_controls.md) | Ad blocking and exceptions, JavaScript and JIT, persistence of WebRTC settings, motion sensor access settings, playback of regular video when protected content is blocked, system autofill and passkeys. Persistence and independence of settings and exceptions. |
| [Android Integration](test_suites/android_integration.md) | Default browser and switching browsers, link sharing between browsers, App Links, opening external links in regular and Incognito modes, Custom Tabs and switching to the full browser, returning to the source application, Share, copying addresses, sharing text, handling phone and email links, attaching photos using the system camera and cancellation. |
| [Files and Media](test_suites/files_media.md) | File downloads, concurrent downloads, pausing, canceling and restarting downloads, download settings, Downloads, file selection and uploads, saved web pages, PDF Viewer, images and GIFs, video playback, recording and downloading. |
| [Network and Errors](test_suites/network_errors.md) | Loss and restoration of internet connectivity, switching between Wi-Fi and mobile data, downloads during connectivity changes, Android Network permission, address and certificate errors, tab independence and VPN disconnection. |
| [Browser Settings](test_suites/browser_settings.md) | Address bar position, homepage, new tab page and its elements, theme selection, settings search, toolbar shortcut, notifications, ending sessions and inactive tab settings. Additional checks: shortcut recommendations, search suggestions and security settings; actual behavior of network policies and inactive tabs is covered in Investigation. |
| [Vanadium WebView](test_suites/webview.md) | Selected WebView provider, page loading and navigation within apps, external links and separate windows, web forms and files, draft and form state preservation, local data, JavaScript and JIT, permissions, media, network and certificate errors, recovery from interruptions and data isolation between the browser and different apps. |
| [Accessibility and Localization](test_suites/accessibility_localization.md) | TalkBack in Browser, Custom Tabs and WebView, focus management, system prompts, text and display scaling, per-site zoom settings, screen rotation, interface languages, long strings, Unicode, bidirectional text and keyboard input. |
| [Updates and Recovery](test_suites/updates_recovery.md) | Recovery after reboot, force stop, network changes and device locking. Additional checks when an update to Browser or WebView is available: versions, navigation, preservation of tabs, groups, bookmarks, history, downloads, sessions, settings and permissions. Extra scenarios are covered in Additional Checks; behavior that needs clarification is covered in Investigation. |
| [Additional Configurations](test_suites/additional_configurations.md) | Split-screen and multiple windows. Additional checks: availability of tab closure across multiple windows, foldable devices, low storage and GrapheneOS updates. Regional filters, referrer, Secure DNS and unconfirmed import behavior are covered in Investigation. |
| [Shortcuts and Web Apps](test_suites/web_apps.md) | Creating and canceling creation of site shortcuts, deleting shortcuts, installing, launching and removing web apps, and bookmark preservation. Offline mode is an additional check; first launch without previously stored data is covered in Investigation. |

## 3. Test Priorities

- Critical - launching Browser and WebView, page loading and navigation, security and privacy, permission enforcement, isolation of sessions, applications and profiles, and preservation of user data.
- High - tabs, history, bookmarks, settings, files and media, Android integrations, network errors, accessibility and recovery from failures.
- Standard - other functional checks and scenarios that do not affect critical user actions.

Select the priority based on the changes, risk of regression and impact on users. A check requiring specific conditions is not necessarily less important.

## 4. Test Conditions

- Use suitable websites and applications from [Test Data](test_data.md).
- Test in the relevant browser mode: regular session, Incognito or Custom Tab.
- When testing WebView, verify the selected provider in Android settings and confirm that the app screen uses Android WebView.
- Test permission prompts, file selection, external link handling and state preservation when these features are supported by the third-party app.
- When testing clearing, deletion, import or updates, use data that can be safely modified or deleted.
- For permissions, forms, site data and network errors, use pages with the required functionality and known behavior. Use a controlled page or server when a controlled response is needed.
- Do not proceed past invalid certificate warnings when testing how security errors are handled.
- Mark a check as not applicable if the feature is not supported in the selected configuration. If the feature is supported but the necessary conditions are unavailable, mark the check as blocked.
- Checks with a known expected result that require specific conditions are listed in [Additional Checks](checklists/additional_checks.md). Run them when the required conditions are available based on changes and risk, not in every quick regression.
- If the expected behavior or reproduction method needs clarification, use the [Investigation Checklist](investigations/investigation_checklist.md).

## 5. Defect Reporting

- Specify where the defect was found: Vanadium Browser, Custom Tab or WebView.
- Specify the browser mode, user profile and configuration if relevant to reproducing the defect.
- For Custom Tabs and WebView, specify the third-party application in which the page is open.
- For WebView, specify the selected provider and its version.
- For update-related defects, specify the component versions before and after the update.
- Include reproduction steps, actual and expected results, and required test data. Attach screenshots, videos or logs where possible.
