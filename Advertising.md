### What
- Support for Max, Admob and IronSource
### Use
- Open `AdSetting`: Open tab `Advertising` in `Magic Panel`


![Unity_nuKYp6KGag](https://github.com/wolf-package/unity-common/assets/102142404/be1277e6-15ab-4940-b7f3-b2577ae22525)


- Here, select `Ad Network` and enter the ad unit id you want to use, don't forget add `Define Symbol`.
- If you use `Runtime auto init`, `Advertising` will be created automatically when you load the scene. Conversely, you would attach `Advertising` to the GameObject in the scene so that the ads can be loaded

![Screenshot 2024-05-16 174541](https://github.com/wolf-package/unity-common/assets/102142404/451834ff-91e3-4ccf-90bd-b0c1d4b4f440)

- Demo API Show Ads

```csharp

    public void ShowBanner()
    {
        Advertising.BannerAd.Show();
    }

    public void HideBanner()
    {
        Advertising.BannerAd.HideBanner();
    }

    public void ShowInter()
    {
        Advertising.InterstitialAd.Show().OnCompleted(() =>
        {
            // handle show inter completed
        });
    }

    public void ShowReward()
    {
        Advertising.RewardAd.Show().OnCompleted(() =>
        {
            // handle show reward completed
        }).OnSkipped(() =>
        {
            // handle skip reward
        });
    }

    public void ShowRewardInter()
    {
        Advertising.RewardedInterstitialAd.Show().OnCompleted(() => { });
    }

    public void ShowAppOpen()
    {
        Advertising.AppOpenAd.Show();
    }

```

### Note: If `Enable GDPR`

- Android: Advertising will only be initialized after user consent allows requesting ads.
- iOS: If ATT is authorized, GDPR compliance will be initialized, and advertising will only be initialized after user consent allows requesting ads.<br> If ATT is not authorized, GDPR compliance will not be initialized, and advertising will proceed without GDPR conditions.
- When using GDPR, make sure you have [created the GDPR message in Admob](https://support.google.com/admob/answer/10113207?hl=vi)
- Advertising is successfully initialized only when the Android logcat shows `currentAdClient: ...`