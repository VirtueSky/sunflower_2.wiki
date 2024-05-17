### Setup
- Open tab `In App Purchase` in `Unity-Common Control Panel`

![Screenshot 2024-05-17 100316](https://github.com/wolf-package/unity-common/assets/102142404/5f1ee4c8-5814-419c-91f3-c4e43b0b5d6e)

- Add data product to list (enter id and select product type), then click `Generate Product`
- Select `Validate Product` and enter `Google Play Store Key`, then click `Obfuscator Key`
- Don't forget add `Define Symbol`

- After clicking `Generate Product`, an `IapProduct.cs` script is generated in the following format

```csharp

        public static class IapProduct
	{
	    public const string ID_REMOVEADS = "com.test.removeads";
	    public static IapDataProduct PurchaseRemoveads()
	    {
		return IapManager.Instance.PurchaseProduct(IapSettings.Instance.IapDataProducts[0]);
	    }

	    public static bool IsPurchasedRemoveads()
	    {
		return IapManager.Instance.IsPurchasedProduct(IapSettings.Instance.IapDataProducts[0]);
	    }

	    public const string ID_1000GEM = "com.test.1000gem";
	    public static IapDataProduct Purchase1000Gem()
	    {
			return IapManager.Instance.PurchaseProduct(IapSettings.Instance.IapDataProducts[1]);
	    }

	    public static bool IsPurchased1000Gem()
	    {
		return IapManager.Instance.IsPurchasedProduct(IapSettings.Instance.IapDataProducts[1]);
	    }

	}

```

### Handle purchase product
- Example 1:
```csharp
    public void OnClickRemoveAds()
    {
        IapProduct.PurchaseRemoveads().OnCompleted(() =>
        {
            // handle purchase success
        }).OnFailed(() =>
        {
            // handle purchase failed
        });
    }

    public void OnClick1000Gem()
    {
        IapProduct.Purchase1000Gem().OnCompleted(() =>
        {
            // handle purchase success
        }).OnFailed(() =>
        {
            // handle purchase failed
        });
    }

```
- Example 2: You create a new script similar to the demo below. then attach it to LoadingScene

```csharp

public class HandlePurchaseIap : MonoBehaviour
{
    private void Awake()
    {
        DontDestroyOnLoad(this.gameObject);
        IapStatic.OnPurchaseSuccess += HandlePurchaseSuccess;
        IapStatic.OnPurchaseFailed += HandlePurchaseFailed;
    }

    void HandlePurchaseSuccess(string id)
    {
        switch (id)
        {
            case IapProduct.ID_REMOVEADS:
                // handle
                break;
            case IapProduct.ID_1000GEM:
                // handle
                break;
        }
    }

    void HandlePurchaseFailed(string id)
    {
        switch (id)
        {
            case IapProduct.ID_REMOVEADS:
                // handle
                break;
            case IapProduct.ID_1000GEM:
                // handle
                break;
        }
    }
}

```

- Note: Example 1 is typically used to handle the user interface after a successful or failed purchase and cannot handle restore purchase. Therefore, you should use example 2 to handle logic for tasks such as removing ads, unlocking skins,...
- Check to see if the product has been purchased
```csharp

    public Button buttonRemoveAds;

    private void OnEnable()
    {
        if (IapProduct.IsPurchasedRemoveads())
        {
            buttonRemoveAds.gameObject.SetActive(false);
        }
    }

```
