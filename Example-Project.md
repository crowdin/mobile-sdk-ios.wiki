### Configuration

Application is configured for [public project](https://crowdin.com/project/applereminders). So you can just simply run it and test. To run the example project, clone the repo, and run `pod install` from the Example directory, then open `AppleReminders.xcworkspace`.

You can find all the needed configuration code in *AppDelegate* file:

```swift
let crowdinProviderConfig = CrowdinProviderConfig(hashString: "<distribution_hash>", sourceLanguage: "en")
let loginConfig = try! CrowdinLoginConfig(clientId: "<client_id>", clientSecret: "<client_secret>", scope: "project")

let crowdinSDKConfig = CrowdinSDKConfig.config().with(crowdinProviderConfig: crowdinProviderConfig)
            .with(loginConfig: loginConfig)
            .with(settingsEnabled: true)
            .with(realtimeUpdatesEnabled: true)
            .with(screenshotsEnabled: true)
CrowdinSDK.startWithConfig(crowdinSDKConfig, completion: { })
```

### App Overview

As in the original application, you can create reminders, add them to groups, create location-based reminders, and so on. 

Here you can see some of the application's screenshots:

| Main screen | List of all reminders | List of scheduled reminders | Create new list |
| :-------------: |:-------------:| :-----:| :----: |
| ![](https://i.imgur.com/KDdajif.png) | ![](https://i.imgur.com/ZCiYs1c.png) | ![](https://i.imgur.com/5Lm1SPf.png) | ![](https://i.imgur.com/0GfDOf5.png) |

#### SDK Settings

Crowdin SDK settings are a floating button with additional SDK features like screenshots and real-time preview. How to set-up it, you can [find here](https://github.com/crowdin/mobile-sdk-ios#advanced-features). 

![](https://i.imgur.com/tkx8Ntu.png)