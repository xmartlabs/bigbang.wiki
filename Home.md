Welcome to the bigbang wiki!

## Assets

The configuration assets are in a [Google Drive folder](PUT LINK).
To access them, ask via email.

The easiest way to copy them in the repo folder, is by downloading the GDrive folder and running the
following:

```bash
./copy-assets.sh path-of-assets-folder
```

If you want to do it manually, or understand the process in order to add keys, see the following
subsections.

### Key stores

`debug.keystore` and `release.keystore` files need to be present in the `app` folder. Also the file
`app/keystore.properties` is needed with the following inside (replace where needed):

```data
store_password=STORE_PASSWORD
key_alias=KEY_ALIAS
key_password=KEY_PASSWORD
```

If you need to create them, run the following in the `app` folder:

```bash
keytool -genkey -v -keystore debug.keystore -alias KEY_ALIAS -keyalg RSA -keysize 2048 -validity 10000
keytool -genkey -v -keystore release.keystore -alias KEY_ALIAS -keyalg RSA -keysize 2048 -validity 10000
```

### Generic keys file

For the following services, add the files `app/src/production/res/values/keys.xml` and
`app/src/staging/res/values/keys.xml` (for each environment) with this empty content:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<resources>
    <string name="SOME_SERVICE" translatable="false">SOME_SERVICE_TOKEN</string>
</resources>
```

### Fabric

In order to use Fabric, create a file `app/fabric.properties` with the content (replace with the
right values):

```data
apiSecret=YOUR_BUILD_SECRET
apiKey=YOUR_API_KEY
```

### GCM

Place the staging and production `google-services.json` files in `app/src/staging` and
`app/src/production` respectively. These are created using [a Google app](https://developers.google.com/mobile/add?platform=android&cntapi=gcm).

## Genymotion

We recommend using [Genymotion](https://www.genymotion.com) emulator.

## Useful plugins

The plugins for Android Studio that we consider useful are:

<dl>
    <dt>.gitignore</dt>
    <dd>For highlighting .gitignore files and finding unused paths in it.</dd>
    
    <dt>Android ButterKnife Zelezny</dt>
    <dd>For automatically binding views with ButterKnife.</dd>
    
    <dt>Android Material Design Icon Generator</dt>
    <dd>Used to add common icons to the projects. Icons come from the <a href="https://design.google.com/icons/">
    Material Icons</a>.</dd>

    <dt>BashSupport</dt>
    <dd>For code highlighting in bash script files.</dd>

    <dt>Fabric for Android Studio</dt>
    <dd>Mainly for Crashlytics Beta releases (AFAIK it's the only way to do this). Also for viewing
    crashes and other Fabric stuff.</dd>

    <dt>Genymotion</dt>
    <dd>For quick access to Genymotion's emulators.</dd>

    <dt>Lombok Plugin</dt>
    <dd>In order to avoid receiving "Cannot resolve symbol/method" errors when using Lombok.</dd>

    <dt>Markdown</dt>
    <dd>Markdown language support.</dd>
</dl>

## Design tips

You can find common color material combinations in [MaterialUp](https://www.materialpalette.com/), which is based on
[Google 500 colors](https://www.google.com/design/spec/style/color.html). Also, [Color Hunt](http://colorhunt.co/) can be used for general color combination inspiration.

## Warning `libpng warning: iCCP: Not recognizing known sRGB profile that has been edited` when building an APK

This happens when unrecognised and unnecessary metadata is present in PNG files. To remove it (you
need `exiftool`):

```bash
find . -path '*src/main/res/*' -name '*.png' -exec exiftool -overwrite_original -all= {} \;
```

[Source](http://stackoverflow.com/a/29162323/1165181)

## Location problems in Genymotion

A Genymotion emulator (with Google Play Services installed) will have more problems with Location
than a mobile. Getting the last known location shouldn't throw null if location is enabled. See
[the different answers and comments here](http://stackoverflow.com/questions/16830047/locationclient-getlastlocation-return-null)
for more info.

## Check for outdated libraries

Run the following:

```bash
./gradlew dependencyUpdates
```

## cURL

[Ok2Curl](https://github.com/mrmike/Ok2Curl) is added so all network activity logs a curl command to be reproduced
easily if desired.

## Use Google Play Services in Genymotion

[Follow this StackOverflow answer](http://stackoverflow.com/a/20013322/1165181).

## Asset Studio

[Android Asset Studio](https://romannurik.github.io/AndroidAssetStudio/index.html) should be used when trying to
generate icons for different screen densities.

## 10 non-intuitive and helpful keymaps

These are not common keymaps in other IDEs and programs, and they are helpful too.

| Description                               | Mac                                   | Non-Mac                    |
| ------------------------------------------| ------------------------------------- | -------------------------- |
| Cut or copy current line                  | <kbd>⌘ X</kbd> / <kbd>⌘ V</kbd>                                           | <kbd>Ctrl + X/C</kbd>               |
| Extract variable, field, method, constant | <kbd>⌘ ⌥ V</kbd> / <kbd>⌘ ⌥ F</kbd> / <kbd>⌘ ⌥ M</kbd> / <kbd>⌘ ⌥ C</kbd> | <kbd>Ctrl + Alt + V/F/M/C</kbd>     |
| File structure popup                      | <kbd>⌘ F12</kbd>                                                          | <kbd>Ctrl + F12</kbd>               |
| Generate code                             | <kbd>⌘ N</kbd>                                                            | <kbd>Alt + Insert</kbd>             |
| Go to declaration                         | <kbd>⌘ Click</kbd>, <kbd>⌘ B</kbd>                                         | <kbd>Ctrl + Click</kbd>, <kbd>Ctrl + B</kbd> |
| Go to previous or next method             | <kbd>^ ↑</kbd> / <kbd>^ ↓</kbd>                                           | <kbd>Alt + Up/Down</kbd>            |
| Move line up or down                      | <kbd>⌘ ⇧ ↑</kbd> / <kbd>⌘ ⇧ ↓</kbd>                                       | <kbd>Ctrl + Shift + Up/Down</kbd>   |
| Rename                                    | <kbd>⇧ F6</kbd>                                                           | <kbd>Shift + F6</kbd>               |
| Search everywhere                         | <kbd>Double ⇧</kbd>                                                       | <kbd>Double Shift</kbd>             |
| Show indention actions and quick-fixes    | <kbd>⌥ ⏎</kbd>                                                            | <kbd>Alt + Enter</kbd>              |
| Auto indent                               | <kbd>⌘ ⌥ L</kbd>                                                          | <kbd>Ctrl + Alt + L</kbd>           |
| Multiple cursors for same selected text   | <kbd>^ G</kbd> / <kbd>^ ⌘ G</kbd>                                         | <kbd>Alt + J</kbd>                  ||

Take into account that some may conflict with OS ones. For more, check out the [IntelliJ IDEA Default Keymap]
(https://resources.jetbrains.com/assets/products/intellij-idea/IntelliJIDEA_ReferenceCard.pdf) or the [IntelliJ IDEA Mac
OS X Default Keymap](https://resources.jetbrains.com/assets/products/intellij-idea/IntelliJIDEA_ReferenceCard_mac.pdf).
