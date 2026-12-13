# Tính Án Phạm Nhân — iOS IPA build

This is a Capacitor 8 project. Capacitor 8 supports iOS 15+ and requires Xcode 26+.

## Important
- This ZIP is source code/configuration, not an IPA.
- Windows can prepare and upload the project, but iOS compilation is performed on macOS (locally with Xcode or in a cloud macOS CI service such as Codemagic).
- The included Codemagic workflow is configured for an Ad Hoc signed IPA. It requires a valid Apple signing certificate and Ad Hoc provisioning profile for bundle ID `vn.app.tinhanphamnhan`, configured in Codemagic. Apple Developer Program membership is generally required for this distribution method.
- Have a parent/guardian manage any paid developer membership and signing credentials. Never share Apple ID passwords, private keys, or certificates with strangers.

## Build on Codemagic from Windows
1. Extract this ZIP.
2. Create a private GitHub repository and upload the contents of this folder to its root. Keep `package.json`, `capacitor.config.ts`, `codemagic.yaml`, `README-IOS.md`, `prepare-windows.bat`, and `www/` at the repository root.
3. Create/sign in to Codemagic and connect the GitHub repository.
4. In Codemagic, configure iOS code signing for bundle ID `vn.app.tinhanphamnhan`: upload the valid signing certificate and matching Ad Hoc provisioning profile, or use the supported Apple signing integration. Do not paste secrets into the repository.
5. Select the `ios-ipa` workflow and start a build.
6. If successful, open the build details and download the `.ipa` from Artifacts.
7. Install only using a supported installation method for the signing type/profile and the registered device.

## Build locally on a Mac
Install Node.js 22+ and Xcode 26+, then run from this project folder:

```bash
npm install
npx cap add ios
npx cap sync ios
cd ios/App && pod install
open App.xcworkspace
```

In Xcode, configure the appropriate signing team/profile, then Archive and export using the supported distribution method.

## App notes
- Original web assets are in `www/`.
- The app stores data in localStorage and IndexedDB. Test persistence and back up important data.
- The original source calls the OpenAI API and stores an API key in localStorage. Do not commit real API keys or share backups containing them.
- The original source contains a note that its 2026 legal-code table is provisional and may be incomplete or inaccurate. Verify legal outputs against official sources.
