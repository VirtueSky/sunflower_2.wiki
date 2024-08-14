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
## AppsFlyer Tracking