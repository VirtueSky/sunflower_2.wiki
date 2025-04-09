Open tab Localization in Magic Panel (`Sunflower` > `Magic Panel` > `Localization` or short cut `Alt/Option + 1` > `Localization`)

![Screenshot 2025-03-31 171854](https://github.com/user-attachments/assets/68e1f73a-f3fa-46c4-8aa1-e5d948232336)

## Setting
- Avaiable Languages: List of languages supported in game localization
- Detect Device Language: First time open app using device language to display locale
- Google Translate API Key: API Keys are generated from the Credentials menu in API & Serivces on the Google Play Cloud Console

![image](https://github.com/user-attachments/assets/9a6c3ef3-eff6-4c71-b1cd-91f4b9c36261)

- Spreasheet Key: your google sheet identifier, from your browser's address bar, you can extract your Google Sheet identifier. The format is like this:

![image](https://github.com/user-attachments/assets/10da1878-759d-4920-92a3-7a1f7945553c)

- Service Account Credential
First, visit [Google API Console](https://console.cloud.google.com/). Pick `API & Services` > `Credentials` from sidebar menu.

Create project if you don't have any. Then pick `Create Credentials` > `Service Account`.

![image](https://github.com/user-attachments/assets/9fc44d7c-ffd1-4606-97a8-249f5ab36bab)

Then please fill in all information

![image](https://github.com/user-attachments/assets/579179cb-5ecf-4aa4-b04e-53e35c181139)

Then create successful now you can get key service account Credential by click your new service account and select `Keys` tab. Pick `Add Key` > `Create New Key`.

![image](https://github.com/user-attachments/assets/29ff2861-3d3f-4848-87b4-16645eb06808)

![image](https://github.com/user-attachments/assets/b7c456a1-2e3b-4ea3-90f7-ff6696316fb8)

After you have downloaded this key, copy its contents and fill in the `Service Account Credential` field

***Note that you need to enable Google Sheet API service on google cloud console***

![image](https://github.com/user-attachments/assets/d12a2de1-d96d-4ff4-9656-8d3be6a4d140)

Now go back to your google sheet and share this sheet with the email of the service account you just created so this account has access

![image](https://github.com/user-attachments/assets/7b350799-61b5-4071-ba61-bee6f8e7a943)

At this point, you can press the import button right next to the spreadsheet field to retrieve all the data from the google sheet and create new locale text if not available. If available, the content will be updated, including changes. like adding a new language

## Explore

![Screenshot 2025-03-31 at 21 35 43](https://github.com/user-attachments/assets/448475d1-9831-449b-91ec-3ae10a9a7ad3)

### Button in bottom bar

- Setting : select locale setting
- Reload : reload data display in explore tree
- Create : menu create locale asset
- Rename : rename selected locale in tree
- Delete : delete selected locale asset in tree
- Import : Import locale data from csv file
- Export : Export current locale data in project to csv file
- Translate By : Translate current selected locale asset in tree (only languages have field empty was translated)
- Translate All : Translate all locale asset in project
- Fill All Localetext: Sync language for all locale text same with list AvailableLanguage
- AppLanguage : button change current language using in project
- Button Plus : add language for selected locale asset
- Button Minus : remove language in selected locale asset

## Usages

Create locale asset
- Option 1: Use button create in bottom bar (Explore tab)

![Screenshot 2025-03-31 at 21 56 59](https://github.com/user-attachments/assets/077a497b-baef-4374-b67d-5ef5e0e2e808)

- Option 2: Right click on folder > Create > Sunflower > Localization > (Select locale asset)

![Screenshot 2025-03-31 at 21 51 08](https://github.com/user-attachments/assets/96a3de47-6e2a-4f67-a5e0-957d28714dff)

Locale asset after created

![Screenshot 2025-03-31 at 21 59 51](https://github.com/user-attachments/assets/3dcaca18-48fc-4a3b-a55c-80c593a3a29c)


Attach locale component in to object you want to localization (ex: `LocaleTextComponent`, `LocaleFontComponent`, `LocaleMaterialComponent`...)

![Screenshot 2025-03-31 at 22 06 21](https://github.com/user-attachments/assets/e4814e77-6dea-431d-acca-798a9da89518)

For example, here we will localize Text loading x% in the game, we will add component `LocaleTextComponent` which will automatically receive components and properties if the object contains `Text` or `TextMeshProUGUI` component.

We will drag the `LocaleText` asset into the variable. If the text changes value like (Loading 10%, Loading 20%, Loading 30%...) we will use format args because the text level here has only one arg so the Format Args array will only have one element. In localeText text_loading we fill in the text as follows

![Screenshot 2025-03-31 at 22 08 35](https://github.com/user-attachments/assets/9557f788-1575-489e-bea2-189e43c7c68b)

Now we want to change the value of the text loading somewhere else, instead of declaring `TextMeshProUGUI` and changing the text as before, we will declare `LocaleTextComponent` and use the `UpdateArgs` function.

```csharp
[SerializeField] private LocaleTextComponent localeTextComponent;

private void OnValueChanged(int percent) { localeTextComponent.UpdateArgs($"{percent}"); }
```
