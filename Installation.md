# Installation

There are two ways to add this repository to your Home Assistant instance.

## Option 1: One-click add (recommended)

Use the **"Add repository to Home Assistant"** badge/link from the repository README. It opens your Home Assistant instance directly and pre-fills the repository URL:

```
https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fihrapsa%2Fhassio-addons.git
```

This requires that your Home Assistant instance is set up with [My Home Assistant](https://www.home-assistant.io/integrations/my/) linking.

## Option 2: Add manually

1. In Home Assistant, go to **Settings → Apps → App Store**.
2. Click the **⋮ (three-dot) menu** in the top right, then **Repositories**.
3. Add the following repository URL:

   ```
   https://github.com/ihrapsa/hassio-addons.git
   ```
4. Close the dialog — the store will refresh and the app(s) from this repository will appear.
5. Click into the app you want (e.g. **HyperHDR**) and click **Install**.

For general background on third-party app repositories, see the official Home Assistant docs: [Installing third-party add-ons](https://www.home-assistant.io/hassio/installing_third_party_addons/).

## After installing

1. Open the app's page.
2. Review/adjust the **Configuration** tab if the app exposes options.
3. Click **Start**.
4. Check the **Log** tab to confirm it started correctly.

See [HyperHDR App](HyperHDR-App) for app-specific configuration notes.