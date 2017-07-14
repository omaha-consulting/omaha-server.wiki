Management of application versions and builds are provided through the Admin panel. You can get access to it by http://your-domain.elasticbeanstalk.com/admin/ 

## Distribution of Windows applications

The distribution of applications for Windows is based on the Omaha protocol. You can find more information about Omaha client [here](https://github.com/google/omaha).

### Applications:

You can add a new application by following the instructions below:

1. In the Admin panel open the “Omaha” section, choose “Applications” and click on the “Add application” button in the right top corner.  
[![Click on the “Add application” button](images/features/app_empty_tab.png)](images/features/app_empty_tab.png)
2. Fill-in the required fields:  
[![Create a new application](images/features/app_form.png)](images/features/app_form.png)  
All applications are identified by a couple of fields:

    * **Id**  is unique identifier in the uuid64 format with braces. Omaha client identifies applications by IDs not by names. Example of a valid ID: _{B502CC20-DCFC-4B40-80C8-C3A281F8C3F7}_. 
    * **App** is an application name. It’s just an alias for *Id*, made for easy identification of the application on the server side.

Also, you can add *Data* objects for your application by clicking on the `Add another Data` link. Data objects allow you to customize the installation process of your application. For example, you can change settings or install related applications.

[![Add another Data](images/features/app_data.png)](images/features/app_data.png)

where

* **Name** indicates a type of the Data object. Legal values are "install", "untrusted" or "". 
* **Index** shows if Name is "install", the numeric index of the requested installation data has blob type.
* **Value** contains settings in the JSON format. For example:
```json
{
    "distribution": {
        "install_flash_player": true,
        "flash_player_url": "http://download.macromedia.com/get/flashplayer/current/licensing/win/install_flash_player_18_plugin.exe"
    },
    "first_run_tabs": [
        "http://www.google.com/"
    ]
}
```

### Channels:

A **channel** identifies the distribution channel of the application (e.g. "stable", "beta", "dev", "canary"). By default Omaha server has 3 channels: **stable**, **beta**, **alpha**. If you need an additional channel follow the next instructions:

1. In the Admin panel open the “Omaha” section, choose “Channels” and click on the “Add channel” button in the right top corner:  
[![Click on the “Add channel” button](images/features/channel_empty_tab.png)](images/features/channel_empty_tab.png)
2. Fill-in the form  
[![Create a new channel](images/features/channel_form.png)](images/features/channel_form.png)  
where **Channel** is a channel name.

### Platforms:

The operating system family that the client is running within (e.g. "win", "mac", "linux", "ios", "android"), or "" if unknown. The operating system name should be transmitted in lowercase with minimal formatting. Default: "". _We use only the "win" platform._

By default Omaha server has 2 platforms: _"win"_ and _"mac"_. If you need another platform, please, follow the following instructions:

1. In the Admin panel open the “Omaha” section, choose “Platforms” and click on the “Add platform” button in the right top corner:  
[![Click on the “Add platform” button](images/features/platform_empty_tab.png)](images/features/platform_empty_tab.png)
2. Fill-in the form  
[![Create a new platform](images/features/platform_form.png)](images/features/platform_form.png)  
where **Platform** is a platform name.

### Versions:

Versions are  installation files which are related to your application and which Omaha client will use for updates. You can add a new version of your application by following the next instructions:

1. In the Admin panel open the “Omaha” section, choose “Versions” and click on the “Add version” button in the right top corner:  
[![Click on the “Add version” button](images/features/version_empty_tab.png)](images/features/version_empty_tab.png)
2. Fill-in the form  
[![Create a new version](images/features/version_form.png)](images/features/version_form.png)  
where:  
* **Is enabled** is the flag showing whether the version is active or not. If the version is inactive, user won’t get it.
* **Is critical** is the flag showing whether the update is critical or not. Critical update will be forcibly installed, even if Omaha server stores a larger version.
* **App** is an application for which the version is created
* **Platform** is an operating system family
* **Channel** is a distribution channel
* **Version** is a numeric version divided by dots. Max value is 255.255.65535.65535.
* **Release notes** is a description of changes done in this version.
File is an installer.

#### Actions

For each uploaded version you can customize a set of actions for different installation stages such as _preinstall_, _install_, _postinstall_ and _update_. The example below shows how to create an action which disables automatic launching of Chrome after installation:

1. Click on the `Add another Action` link to show the New Action form
2. Fill-in the form  
[![Create a new action](images/features/action_form.png)](images/features/action_form.png)  
where
* **Event** is a fixed string denoting when this action should be run. One of
"preinstall", "install", "postinstall" and "update".
* **Run (optional)** is a name of an installer binary to run. 
* **Arguments (optional)** contains arguments to be passed to that installer binary.
* **Successurl (optional)** is A URL to be opened using the system's default web browser on a successful install.
* **Terminateallbrowsers (optional)** If "true", close all browser windows before starting the installer binary.
* **Successsaction (optional)** is a fixed string denoting some action to take in response to a successful install. One of: "default", "exitsilently" and "exitsilentlyonlaunchcmd".
* **Other attributes** are additional attributes which will be passed in the Action tag.

Also you can set up partial updates, you can read about it on the [Add partial update page](../Partial-updates/).

## Distribution of Mac applications

The distribution of applications for Mac users is based on the Sparkle protocol. If you would like to use Mac updates, firstly, you should create Application and Channel as it’s described above.

### Creating a sparkle version

Version - is a .dmg file of your application.

1. In the Admin panel open the “Sparkle” section, choose “Sparkle versions” and click on the “Add sparkle version” button in the right top corner:  
[![Click on the “Add sparkle version” button](images/features/sparkle_empty_tab.png)](images/features/sparkle_empty_tab.png)
2. Fill-in the form  
[![Create a new sparkle version](images/features/sparkle_form.png)](images/features/sparkle_form.png)  
where:  
* **Is enabled** is the flag showing whether the version is active or not. If the version is inactive, user won’t get it.
* **Is critical** is the flag showing whether the update is critical or not. Critical update will be forcibly installed, even if Omaha server has a version with a bigger version number.
* **App** is an application for which the version is created
* **Channel** is a distribution channel
* **Version** is a numeric version divided by dots. Max value is 255.255.65535.65535.
* **Release notes** is a description of changes done in this version.
* **File** is a dmg file
* **DSA signature** is a DSA signature of the dmg file

More information about Sparkle publishing you can find [here](https://sparkle-project.org/documentation/publishing/).
