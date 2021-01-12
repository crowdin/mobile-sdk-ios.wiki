### Apple's Reminders

Simple clone application for apple reminders app. The original repository you can [find here](https://github.com/atticus183/AppleReminders).

**Features**
- 100% programmatic, no storyboard 
- Realm Mobile Database for local storage 
- Swift Package Manager to manage Realm and SwiftDate 
- UICollectionViewDiffableDataSource and UITableViewDiffableDataSource 
- Contacts framework to allow users to select from their contacts to assign to a reminder 
- Developed a custom approach to reuse the view controller to view Today, Scheduled, All, Flagged, by List, and Searching reminders 


### Configuration

Application is configured for [public project](https://crowdin.com/project/applereminders). So you can just simply run it and test. To run the example project, clone the repo, and run `pod install` from the Example directory, and open `AppleReminders.xcworkspace`. In case of any troubles feel free to [open an issue](https://github.com/crowdin/mobile-sdk-ios/issues/new).

You can found all needed configuration code in *AppDelegate* file:

```swift
let crowdinProviderConfig = CrowdinProviderConfig(hashString: "972b2fc38ef7ac1fb442228106i",
                                              sourceLanguage: "en")
let loginConfig = try! CrowdinLoginConfig(clientId: "RSd7wgg2g5A1RRJnsfgI",
                                      clientSecret: "fah9fUReHXlEgK8CScmo7m4F9IU3vZ8tU06PqWto",
                                             scope: "project")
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

#### Language Settings

To open the language setting screen you should tap on the gear icon at bottom of the main screen.
On this screen you can see all available localizations from the Crowdin server, supported by the current project. By clicking on items you can switch between different localizations in the app. 
| | |
| :-: | :-: | 
| ![](https://i.imgur.com/0rngrDa.png)| ![](https://i.imgur.com/NbHpTnt.png) |

#### SDK Settings 

Crowdin SDK settings are a floating button with additional SDK features like screenshots and real-time preview. How to set-up it, you can [find here](https://github.com/crowdin/mobile-sdk-ios#advanced-features). 

![](https://i.imgur.com/tkx8Ntu.png)