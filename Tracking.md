## Firebase Analytic Tracking

![Screenshot 2024-08-14 111356](https://github.com/user-attachments/assets/92031d4e-dbcb-438c-84e3-0006a4a4c1e1)

- Open tab `Firebase` in Unity-Common control panel to install firebase analytics and define symbols
- Tracking 
```csharp
    public void StartLevel(int level)
    {
        FirebaseTracking.TrackEvent("StartLevel", "Level", level.ToString());
    }

    public void ClickButton()
    {
        FirebaseTracking.TrackEvent("ClickButton");
    }
```
## Adjust Tracking

![Screenshot 2024-08-14 112532](https://github.com/user-attachments/assets/d73a273a-2290-400a-911a-2b980969abb4)


- Open tab `Adjust` in Unity-Common control panel to install Adjust sdk and add define symbols
- Create `AdjustSetting` and enter `AppToken`
- Init `Adjust Start Tracking`
```csharp
    private void Start()
    {
        AppTracking.StartTrackingAdjust();
    }
```
- Tracking 
```csharp
    public void StartGame()
    {
        AdjustTracking.TrackEvent("sawdsfawf");
    }
```

## AppsFlyer Tracking

![Screenshot 2024-08-14 113002](https://github.com/user-attachments/assets/5a689d32-f35b-4105-afcd-23bad77b826a)

- Open tab `AppsFlyer` in Unity-Common control panel to install AppsFlyer sdk and add define symbols
- Create `AppsFlyerSetting` and enter `DevKey`
- Init `AppsFlyer Start Tracking`
```csharp
    private void Start()
    {
        AppTracking.StartTrackingAppsFlyer();
    }
```
- Tracking
```csharp
    public void StartLevel(int level)
    {
        AppsFlyerTracking.TrackEvent("StartLevel", "Level", level.ToString());
    }

    public void ClickButton()
    {
        AppsFlyerTracking.TrackEvent("ClickButton");
    }
```