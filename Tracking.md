(Note: From version 1.3.4, will use scriptable to tracking)
## Firebase Analytics Tracking

- Install Firebase Analytics and add define symbols

![Screenshot 2024-09-04 174221](https://github.com/user-attachments/assets/36726048-685e-46c0-9ea5-2d82f48c774d)


![Screenshot 2024-08-14 103345](https://github.com/user-attachments/assets/0546b35b-ad4a-4142-9282-6311c9b9fc47)



- Create scriptable tracking firebase from sunflower control panel
(or `right click` -> `Sunflower2` -> `Tracking Event` -> `Firebase Analytic`)

![Screenshot 2024-02-28 152556](https://github.com/VirtueSky/sunflower/assets/102142404/801ed6cf-c73c-4574-8b1b-71fcee98cfe1)

- Has scriptable log event no parameter and scriptable log event (1,2,3,4,5,6) parameter
- You need to fill in `Event Name` and `Parameter Name` (for scriptable log event has parameter)
- Tracking event

```csharp

    public TrackingFirebaseNoParam logEventStartGame;
    public TrackingFirebaseOneParam logEventWinLevel;

    void StartGame()
    {
        logEventStartGame.TrackEvent();
    }

    void WinLevel(string levelName)
    {
        logEventWinLevel.TrackEvent(levelName);
    }

```
## Adjust Tracking
- Open tab `Adjust` in Sunflower Control Panel to install adjust sdk and add define symbol
- Create `AdjustSettings` and enter `AppToken`
- Create `scriptable tracking adjust`

![Screenshot 2024-09-04 175512](https://github.com/user-attachments/assets/b0fb9fad-dcf1-45dd-8419-21c9d183a55b)


- Init start tracking adjust
```csharp
    private void Start()
    {
        AppTracking.StartTrackingAdjust();
    }
```
- Tracking event
```csharp
    public TrackingAdjust trackingStartGame;

    void TrackingStartGame()
    {
        trackingStartGame.TrackEvent();
    }
```


## AppsFlyer Tracking
- Open tab `AppsFlyer` in Sunflower Control Panel to install AppsFlyer sdk and add define symbol
- Create `AppsFlyerSetting` and enter `DevKey`
- Create `Scriptable Tracking AppsFlyer`

![Screenshot 2024-09-04 175522](https://github.com/user-attachments/assets/a88b581b-6644-4cb4-a9b5-f665a60096a1)


- Init start tracking appsflyer
```csharp
    private void Start()
    {
        AppTracking.StartTrackingAppsFlyer();
    }
```
- Tracking event
```csharp
    public TrackingAppsFlyerNoParam trackingStartGame;

    void TrackingStartGame()
    {
        trackingStartGame.TrackEvent();
    }
```
