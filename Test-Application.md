To run the example project, clone the repo, and run `pod install` from the Example directory and open `CrowdinSDK.xcworkspace`.

### Configuration
Application is configured in *AppDelegate* file.

### Test Application screens

#### Main
Simple screen which has 3 labels with localized strings:

Simple localized string for key - "test_key", local value - "Test [BUNDLE]", crowdin value - "Test [CW]".
Formated localized string for key - test_with_format_key, local value - "Test parameter - %@ [BUNDLE]", crowdin value - "Test parameter - %@ [CW]". Here %@ is replaced with "Parameter" string.
Plurals localized string for key - "johns pineapples count", local value - "John has %u pineapples", crowdin value - "John has %u pineapples".

#### Details
On this screen adds more standard iOS controls with test localized strings.

#### Menu

Simple menu(not standard iOS component) for simple navigation across all application screens. Here listed all application screens:

- Main
- Explorer
- Plurals
- Strings
- Settings

#### Explorer
The screen which display all files stored in applications Documents folder with a possibility to view it.

#### Plurals
The screen which display all plurals downloaded from the Crowdin server for current locale.

#### Strings
The screen which display all strings downloaded from the Crowdin server for current locale.

#### Settings
On this screen you can see all available localization in the app. This screen has two sections. In the first section listed all local localizations. By clicking on items in the first section you can set local localization (it requires application restart).

In the second section listed all localizations from the Crowdin server, supported by the current project. By clicking on items in the second section you can switch between different localizations in the app.

