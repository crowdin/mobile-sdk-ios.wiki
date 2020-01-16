## CrowdinLocalizationProvider

Default localization provider for *CrowdinSDK*. This class works with Crowdin content delivery API, downloads localization files and substitutes device localization with downloaded.

## LocalLocalizationProvider

Provider implementation will extract localization strings from the application bundle and add append it with the following format: `'local string' [cw]`.

This provider recommended using only for testing purposes.

To use this localization provider you should setup *CrowdinSDK* with custom provider:

**Swift:**

In *AppDelegate.swift* file add:

```swift
import CrowdinSDK
```

In the `application` method add:

```swift
CrowdinSDK.start(LocalLocalizationProvider())
```

**Objective-C:**

In *AppDelegate.m* file add:

```objective-c
@import CrowdinSDK or #import<CrowdinSDK/CrowdinSDK.h>.
```

In the `application` method add:

```objective-c
[CrowdinSDK startWith:[LocalLocalizationProvider new]];
```

After the application will start it SDK will detect current device localization and extract all strings and plurals for this localization add append it with ' [cw]' string.