This guide is meant to show how to configure a TIBET Electron application to leverage auto-update capability, as well as being a signed and notarized application for Mac OS X.

1. Clone a new project, using TIBET's Electron DNA, to give an initial shell of an application.

`tibet clone MyApp --dna electron`
`cd MyApp`

1a. For now, until the `electron-builder` library is updated, we need to use `yarn` 2.X, but in a mode where it creates a `node_modules` directory:

Install yarn 2.X:

`npm install yarn`

`yarn set version berry`

Add the following line to the `.yarnrc.yml` file in the project directory:

`nodeLinker: node-modules`

Replace the `electron-builder` entry in the `devDependencies` section of the project's `package.json` file with:

```
"app-builder-lib": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=app-builder-lib",
"builder-util": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=builder-util",
"builder-util-runtime": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=builder-util-runtime",
"dmg-builder": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=dmg-builder",
"electron-builder": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-builder",
"electron-builder-squirrel-windows": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-builder-squirrel-windows",
"electron-forge-maker-appimage": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-forge-maker-appimage",
"electron-forge-maker-nsis": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-forge-maker-nsis",
"electron-forge-maker-nsis-web": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-forge-maker-nsis-web",
"electron-publish": "TechnicalPursuit/electron-builder#head=tpi-patches&workspace=electron-publish",
```

Let `yarn` install all of the modules in the project:

`yarn`

Link TIBET into the project using `npm`:

`npm link tibet`

OR:

1b. If we're using an updated `electron-builder` library, then the standard NPM command will work:

`tibet init`

2. Build the app and freeze a copy of TIBET into the project to make it self-contained. We need to specify both the `--standalone` and `--source` flags here to get both the 'server' code and the source code for TIBET.

`tibet build`

`tibet freeze --standalone --source`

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

5a.  For now, until the `electron-builder` library is updated, the DNA does not have these 2 fields in these fields (they are supported by our fork), but they need to be added to the `mac:` section:

```
"strictVerify": false,
"ignore": ".*\\.app$"
```

6. Add the following section to the `electron-builder-publish.json` file **only** (in the top-level). Again, this one is for GitHub Releases:

```
"publish": [{
    "provider": "github",
    "token": "YOUR_GITHUB_ACCESS_TOKEN"
}],
```

7. Set up your certificates in Xcode so that you have both Developer ID Application and Developer ID Installer certificates in your keychain. See below for a link to an article for more information about installing certificates using Xcode.

`https://medium.com/@johndyer24/creating-and-deploying-an-auto-updating-electron-app-for-mac-and-windows-using-electron-builder-6a3982c0cee6`

8. Obtain notarization app login/password and configure shell variables to contain them. You can generate this password by logging into your Apple Developer account and generating one from there: `https://appleid.apple.com/account/manage`

```
export APPLEID="YOUR_APPLE_DEVELOPER_ID"
export APPLEIDPASS="YOUR_APPLE_NOTARIZATION_PASSWORD"
```

TROUBLESHOOTING:

If you get the following error message:
`xcrun: error: unable to find utility "altool", not a developer tool or in PATH`

run the following command from a Terminal:

`sudo xcode-select -s /Applications/Xcode.app`