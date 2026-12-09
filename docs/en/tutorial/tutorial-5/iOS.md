# Tutorial 5 - Taking it mobile: iOS

To compile iOS applications we'll need Xcode, which is available for free from [the macOS App Store](https://apps.apple.com/au/app/xcode/id497799835?mt=12). Once Xcode is installed, launch it from Applications and accept the Xcode License Agreement. Next, Xcode will show which components are built-in, and which components you may download. Select the checkbox next to iOS (followed by the current version number), and then click "Download and Install" to install it. Xcode will install the system components, followed by the iOS Simulator.

Once we've got Xcode and the iOS simulator installed, we can take our application and deploy it as an iOS app.

The process of deploying an application to iOS is very similar to the process for deploying as a desktop application. First, you run the `create` command - but this time, we specify that we want to create an iOS application:

```console
(beeware-venv) $ briefcase create iOS

[helloworld] Generating application template...
Using app template: https://github.com/beeware/briefcase-iOS-Xcode-template.git, branch v0.4.8
...

[helloworld] Installing support package...
...

[helloworld] Installing application code...
Installing src/helloworld... done

[helloworld] Installing requirements...
...

[helloworld] Installing application resources...
...

[helloworld] Removing unneeded app content...
...

[helloworld] Created build/helloworld/ios/xcode
```

Once this completes, we'll have a `build/helloworld/ios/xcode` directory containing an Xcode project, as well as the support libraries and the application code needed for the application.

You can then use Briefcase to compile your app using `briefcase build iOS`:

```console
(beeware-venv) $ briefcase build iOS
Automatically selected iPhone 17e simulator on iOS 27.2

[helloworld] Updating app metadata...
Setting main module... done

[helloworld] Building Xcode project...
...
Building... done

[helloworld] Built build/helloworld/ios/xcode/build/Debug-iphonesimulator/Hello World.app
```

We're now ready to run our application, using `briefcase run iOS`. This will start the iOS simulator, install your app, and start it.

```console
(beeware-venv) $ briefcase run iOS
Automatically selected iPhone 17e simulator on iOS 27.2

[helloworld] Starting app on an iPhone 17e simulator running iOS 27.2 (device UDID 5A720FFD-BA16-4FF3-9B51-CA8FC7717449)
Device Hub has been started. You may need to select an iPhone 17e simulator running iOS 27.2 in the GUI.
Opening simulator... done

[helloworld] Installing app...
Uninstalling any existing app version... done
Installing new app version... done

[helloworld] Starting app...
Launching app... done

[helloworld] Following simulator log output (type CTRL-C to stop log)...
===========================================================================
...
```

You may need to select the device from the sidebar of the Xcode Device Hub; once you do, you should see your iOS application:

![Hello World Tutorial 5 window, on iOS](../../images/iOS/tutorial-5.png)

/// caption

///

While the app is running, you'll see a series of Simulator log output messages in the console. Typing Ctrl+C into the terminal will halt the messages in the console, and terminate the app in the simulator.

Briefcase will deploy to an "SE-class" device (e.g., an iPhone 17e) by default. If you want to test your app on a different type of device (e.g., an iPhone Pro, iPad, or iPhone Duo), you can run `briefcase run iOS -d`. This will display a menu that allows you to select the type of device to simulate. If you've got simulators for multiple iOS SDK versions installed, you will first be asked which iOS version you want to target:

```console
(beeware-venv) $ briefcase run iOS -d

-- iOS Version ---------------------------------------------------------------

Select iOS version:

  1) iOS 26.5
  2) iOS 27.0
  3) iOS 27.2
  4) Physical devices

iOS Version: 3

-- Simulator -----------------------------------------------------------------

Select simulator device to use:

  1) iPad (A16)
  2) iPad Air 11-inch (M4)
  3) iPad Air 13-inch (M4)
  4) iPad Pro 11-inch (M5)
  5) iPad Pro 13-inch (M5)
  6) iPad mini (A20 Pro)
  7) iPhone 17
  8) iPhone 17e
  9) iPhone 18 Pro
  10) iPhone 18 Pro Max
  11) iPhone Air
  12) iPhone Duo

Simulator:
```

The options you are shown may differ from the options shown in this output, depending on the version of Xcode you have installed, and the simulators you have downloaded.

If you know ahead of time which iOS simulator you want to target, you can tell Briefcase to use that simulator by providing a `-d` (or `--device`) option, using the name of the device:

```console
(beeware-venv) $ briefcase run iOS -d "iPhone 17"
```

If you have multiple iOS versions available, Briefcase will pick the highest iOS version; if you want to pick a particular iOS version, you tell it to use that specific version:

```console
(beeware-venv) $ briefcase run iOS -d "iPhone 17::iOS 26.5"
```

Or, you can name a specific device UDID:

```console
(beeware-venv) $ briefcase run iOS -d 5A720FFD-BA16-4FF3-9B51-CA8FC7717449
```

## Next steps

We've now got an application on our phone! Is there anywhere else we can deploy a BeeWare app? Turn to [Tutorial 6](../tutorial-6.md) to find out...
