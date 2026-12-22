# Vanadium - Master Test Plan

## 1. Overview

Vanadium is a Chromium-based browser and the system WebView provider in GrapheneOS.

This plan describes what to test manually in Vanadium Browser, WebView and their Android integrations, how to approach testing, and when to start and finish testing.

## 2. Objectives

- Verify the core functionality of the browser and WebView.
- Verify integration with Android and third-party applications.
- Verify browser settings and site permissions.
- Verify security and privacy protections.
- Verify data isolation across regular and Incognito sessions, applications and user profiles.
- Verify that user data is not lost or corrupted.
- Verify application stability and recovery from errors and failures.
- Verify compatibility with supported device configurations.
- Verify accessibility, localization and UI rendering.
- Verify that updates preserve user data and settings.
- Identify regressions introduced by application changes.

## 3. Scope

### In Scope

- Vanadium Browser functionality.
- System WebView functionality.
- Custom Tabs.
- Integration with Android and third-party applications.
- Browser settings and site permissions.
- Security and privacy.
- User data management.
- Operation in different user profiles.
- Accessibility, localization and user interface.
- Stability and recovery from failures.
- Application updates.

### Out of Scope

- Testing the functionality of third-party websites and applications themselves.
- Android functionality unrelated to Vanadium.
- Chromium internals that cannot be tested manually.
- Automated testing.
- Specialized security testing and penetration testing.
- Load and performance testing using specialized tools.

## 4. Testing Types

- Smoke Testing - verify core application functionality.
- Functional Testing - verify application features, including positive, negative and boundary scenarios.
- Regression Testing - verify existing functionality after changes.
- Integration Testing - verify interactions with Android, WebView and third-party applications.
- UI/UX Testing - verify the interface and usability.
- Accessibility Testing - verify application accessibility.
- Localization Testing - verify localization and text rendering.
- Compatibility Testing - verify functionality across supported configurations.
- Security and Privacy Testing - verify permissions, protections and data isolation.
- Stability and Recovery Testing - verify stability and recovery from failures.
- Update Testing - additional checks of functionality and data preservation when a suitable update is available.
- Exploratory Testing - explore application behavior.

## 5. Test Environment

### Devices and OS

- Available physical devices running GrapheneOS.
- Android emulators for checks that do not require a physical device or GrapheneOS-specific components.

### Application

- Vanadium Browser.
- Vanadium WebView.

### Configurations

- Owner and additional user profiles.
- Light, dark and system themes.
- Gesture and three-button system navigation.
- Different interface languages.
- Different font and display sizes.
- Portrait and landscape orientations.
- Wi-Fi, mobile data and no internet connection.
- Different Android permission settings.
- Different site permission settings.
- Different default browser settings.
- Different application and user data states.
- Limited available storage.

Select configurations based on the changes, functionality under test and available test environment.

### Tools

- Android Debug Bridge (ADB).
- Android Studio.
- Logcat.
- Third-party applications for checking browser, Custom Tabs and WebView integrations.
- [Test Data](test_data.md) - websites and applications for testing.

## 6. Test Approach

- Identify what to test based on the changes and related functionality.
- Prioritize important functionality and areas with a high risk of regression.
- Prepare the required environment, data and applications.
- Run smoke tests before further testing.
- Verify new functionality and bug fixes.
- Check how changes affect related functionality.
- Run targeted or full regression testing, depending on the changes and risks.
- Verify affected integrations and dependencies.
- Test Vanadium Browser, Custom Tabs and WebView separately when affected by changes.
- When a suitable update is available, verify affected components and preservation of data and settings.
- Test upgrades from the previous version and clean installations when suitable builds and conditions are available. Update checks are not part of the mandatory quick regression.
- Run applicable [Additional Checks](checklists/additional_checks.md) when the required conditions are available. Do not include them automatically in the mandatory quick regression.
- Use the [Investigation Checklist](investigations/investigation_checklist.md) as needed to clarify behavior and reproduction methods.
- Report defects and record test results.
- Retest fixed defects.

## 7. Entry and Exit Criteria

### Entry Criteria

- A build is available for testing.
- Information about changes and fixes is available.
- The changes to be verified are clear.
- The test environment is ready.
- The required test data is ready.

### Exit Criteria

- All planned checks applicable to the test environment have been completed.
- Required smoke and regression checks have passed.
- No blocker or critical defects remain open.
- Fixed defects have been retested.
- Defects found during testing have been reported.
- Blocked and not applicable checks are marked separately.
- Blocked mandatory checks are not counted as passed.

## 8. References

### QA Documentation

- [Functional Test Plan](functional_test_plan.md)
- [Smoke Checklist](checklists/smoke.md)
- [Regression Checklist](checklists/regression.md)
- [Additional Checks](checklists/additional_checks.md)
- [Test Suites](test_suites/)
- [Investigation Checklist](investigations/investigation_checklist.md)
- [Test Data](test_data.md)

### Official Documentation

- [Vanadium](https://grapheneos.org/features#vanadium)
- [Web Browsing](https://grapheneos.org/usage#web-browsing)
- [Vanadium Repository](https://github.com/GrapheneOS/Vanadium)
