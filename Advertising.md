### What
- Support for Max and Admob
### Use
- Open `AdSetting`: Open tab Advertising in Unity-Common Control Panel

![Unity_kL94kjBl5G](https://github.com/wolf-package/unity-common/assets/102142404/57e1090a-9d9d-44c4-ab4e-d62bac2cf38f)

- Here, select `Ad Network` and enter the ad unit id you want to use, don't forget add `Define Symbol`.
- If you use `Runtime auto init`, `Advertising` will be created automatically when you load the scene. Conversely, you would attach `Advertising` to the GameObject in the scene so that the ads can be loaded

![Screenshot 2024-05-16 174541](https://github.com/wolf-package/unity-common/assets/102142404/451834ff-91e3-4ccf-90bd-b0c1d4b4f440)

- Demo API Show Ads

```csharp

    public void ShowBanner()
    {
        Advertising.Instance.ShowBanner();
    }

    public void HideBanner()
    {
        Advertising.Instance.HideBanner();
    }

    public void ShowInter()
    {
        Advertising.Instance.ShowInterstitial().OnCompleted(() =>
        {
            // handle show inter completed
        });
    }

    public void ShowReward()
    {
        Advertising.Instance.ShowReward().OnCompleted(() =>
        {
            // handle show reward completed
        }).OnSkipped(() =>
        {
            // handle skip reward
        });
    }

    public void ShowRewardInter()
    {
        Advertising.Instance.ShowRewardedInterstitial().OnCompleted(() => { });
    }

    public void ShowAppOpen()
    {
        Advertising.Instance.ShowAppOpen();
    }

```