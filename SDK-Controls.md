### Description

Crowdin SDK Controls - UI widget for easy access to the main features of the Crowdin SDK. The component can be drag-and-dropped to any position of a device's screen, and it has the following states:


Collapsed (floating Crowdin icon)    |  Expanded   |    Expanded (logged-in)
:-------------------------:|:-------------------------:|:----------------------:|
<img src="https://github.com/crowdin/mobile-sdk-ios/blob/docs/crowdin_controls_collapsed.png?raw=true" width="250" height="500" />  |  <img src="https://github.com/crowdin/mobile-sdk-ios/blob/docs/crowdin_controls_opened_1.png?raw=true" width="250" height="500" />   |   <img src="https://github.com/crowdin/mobile-sdk-ios/blob/docs/crowdin_controls_opened_2.png?raw=true" width="250" height="500" />


The expanded state provides the following action buttons:

- *Log In/Out*: launch authorization flow or clear user authorization data on logout. Authorization is needed for the *Screenshots* and *Real-Time Preview* features.
- *Real-time preview*: open/close WS connection that is required to work with Crowdin editor. Also, this is using in the "Reload Translations" option.
- *Capture screenshots*: capture a screenshot of the current screen with all the tagged strings and upload it to Crowdin.
- *Reload Translations*:
    - if Real-Time Preview is ON: it will fetch all the **latest translations** from the Crowdin project and apply them to UI.
    - if Real-Time preview is OFF: it will fetch the translations from the **distribution** and apply them to UI.
- *Logs*: Provides a detailed log of all actions made by SDK (API calls, Content loading, etc)

**Note:** SDK controls should not be used in a production environment. It aimed only for use in the development or staging step.

---

### Installation

Add the following code to your Podfile:

```swift
use_frameworks!
target 'your-app' do
  pod 'CrowdinSDK'
  pod 'CrowdinSDK/LoginFeature' // Required for Screenshots
  pod 'CrowdinSDK/Screenshots' // Required for Screenshots
  pod 'CrowdinSDK/RealtimeUpdate' // Required for Real-Time Preview
  pod 'CrowdinSDK/Settings' // Add SDK Controls widget
end
```

Add the following option to your Crowdin SDK configuration:

```swift
   ...
   .with(settingsEnabled: true) // To enable SDK Controls widget
   ...
```

**Note:** Please make sure that you made all the necessary configurations (see [Screenshots](https://github.com/crowdin/mobile-sdk-ios#screenshots) or [Real-Time Preview](https://github.com/crowdin/mobile-sdk-ios#real-time-preview) configurations).