Steps to integrate an exchange plugin into `edge-react-gui`.

### API keys
Modify `env.json` and `env.sample.json`
See the sample file to see how to set up the api key. Mirror this in your local env.json file.
 
**Add to EdgeCoreManager**
See how the plugins are set up in `src/components/core/EdgeCoreManager.js`

### Logos. 
**Android**

200x 70 in `android/app.src/main/res/mipmap-mdpi/ <filename_all_lower_case>.png`

400 x 140 in `android/app.src/main/res/drawable-xxhdpi/<filename_all_lower_case>.png`

600x 210 in `android/app.src/main/res/drawable-xxxhdpi/<filename_all_lower_case>.png`


**iOS**

200x 70 `ios/SplashScreenResource/<filename_all_lower_case>.png`

400 x 140 `ios/SplashScreenResource/<filename_all_lower_case>@2x.png`

600x 210 `ios/SplashScreenResource/<filename_all_lower_case>@3x.png`


**Settings Exchange logos:**

64 x 64 In `src/assets/images/exchange/<filename>.png`

**Javascript files **

`src/components/scene/ExchangeSettingsScene.js` Look at how other plugins are integrated into these pages. 

`src/components/scene/CryptoExchangeScene.js`
If your plugin needs to have a user signed into an account for KYC , look at how ShapeShift is handled in getKYCToken function

`src/components/scene/CryptoExchangeQuoteScene.js`
If your plugin requires an acknowledgement of some KYC feature look at how changelly is set up in the checkForKYC function. 

# Core Plugin Checklist

These are the steps you need to simply make the plugin available in the core, regardless of the user interface:

1. Plugin exists in `edge-exchange-plugins`
2. Plugin is exported from `edge-exchange-plugins/src/index.js`
3. You have done `yarn updot edge-exchange-plugins && yarn postinstall` inside the edge-react-gui project
4. You have added the plugin to `contextOptions` in `edge-react-gui/../EdgeCoreManager.js`
5. If the plugin depends on `ENV.TOTLE_INIT`, you have added a `TOTLE_INIT` section to env.json.



