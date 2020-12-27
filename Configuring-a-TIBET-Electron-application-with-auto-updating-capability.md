This guide is meant to show how to configure a TIBET Electron application to leverage auto-update capability, as well as being a signed and notarized application for Mac OS X.

1. Clone a new project, using TIBET's Electron DNA, to give an initial shell of an application.

```
tibet clone MyApp --dna electron
cd MyApp
```

Initialize the project using the standard TIBET command to do so:

```
tibet init
```

2. Build the app (making sure to produce a minified version) and freeze a copy of TIBET into the project to make it self-contained. We need to specify both the `--standalone` and `--source` flags here to get both the 'server' code and the source code for TIBET.

```
tibet build --minify
tibet freeze --standalone --source
```

3. Go to the `package.json` file and add the following two entries to the `scripts:` entry:

```
"pack": "electron-builder build --mac --win --publish never --config ./etc/electron-builder-pack.json",
"publish": "electron-builder build --mac --win --publish always --config ./etc/electron-builder-publish.json"
```

4. Update the `repository` field of the `package.json` file to the repository to publish the release to. This is one for GitHub Releases:

```
"repository": {
    "type": "git",
    "url": "https://github.com/MyOrganization/MyApp.git"
}
```

5. Go to the `./etc/` directory in the project directory and edit the `electron-builder-pack.json` and `electron-builder-publish.json` files that support Mac signing and publishing and edit the `appId` field to match your organization. This will initially be something like: `org.electronjs.MyApp` and should be changed to something like `com.MyOrganization.MyApp`.

6. Add the following section to the `electron-builder-publish.json` file **only** (in the top-level). Again, this one is for GitHub Releases:

```
"publish": [{
    "provider": "github",
    "token": "YOUR_GITHUB_ACCESS_TOKEN"
}],
```

7. Set up your certificates in Xcode so that you have both Developer ID Application and Developer ID Installer certificates in your keychain.
[Creating and deploying an auto-updating Electron app for Mac and Windows](https://medium.com/@johndyer24/creating-and-deploying-an-auto-updating-electron-app-for-mac-and-windows-using-electron-builder-6a3982c0cee6)

8. Obtain notarization app login/password and configure shell variables to contain them. You can generate this password by logging into your Apple Developer account and generating one from there: `https://appleid.apple.com/account/manage`

```
export APPLEID="YOUR_APPLE_DEVELOPER_ID"
export APPLEIDPASS="YOUR_APPLE_NOTARIZATION_PASSWORD"
```

TROUBLESHOOTING:

If you get the following error message:
`xcrun: error: unable to find utility "altool", not a developer tool or in PATH`

run the following command from a Terminal:

```
sudo xcode-select -s /Applications/Xcode.app
```

If you get an email from Apple that says that they could not notarize the application, you can check the notarization logs by issuing the following command. Note that the notarization request identifier can be found in the email:

```
"/usr/bin/xcrun" altool --verbose --notarization-info NOTARIZATION_REQUEST_IDENTIFIER -u "YOUR_APPLE_DEVELOPER_ID" -p "YOUR_APPLE_NOTARIZATION_PASSWORD"
```