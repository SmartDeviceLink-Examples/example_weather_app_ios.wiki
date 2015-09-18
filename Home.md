# iOS Mobile Weather Tutorial

This tutorial is designed to show you how to include the SmartDeviceLink SDK in your app and to help you get your app’s features onto the vehicle’s infotainment head unit. This tutorial uses an example app called MobileWeather to demonstrate the implementation of the SDK.
The code for MobileWeather can be cloned from the following repository.

```
$ git clone https://github.com/smartdevicelink/sdl_mobileweather_tutorial_ios.git
```

Please checkout the original source code of MobileWeather without any code related to SmartDeviceLink using the “clean” tag. Every step of this tutorial is based on this clean code.

```
$ cd sdlmobile_ios_mobileweather_tutorial
$ git checkout clean
```


You should now be able to open the project and build the app for your device. Every step of this tutorial can be checked out using tags for reference and debugging as you follow along. To simplify the operations with the repository we recommend using a graphical git application e.g. Atlassian SourceTree.

First, open and run the project in order to get used to the native version of MobileWeather. The app will ask you for an API key, which you can get from `https://developer.forecast.io/` after registering. Then, go to the Settings app on your phone or simulator and enter your API key in the MobileWeather settings. After familiarizing yourself with the native version, close Xcode and the terminal.

### [Home](Home)
### [Section 1: Preparation](Section-1-Preparation)
### [Section 2: Basic communication](Section-2-Basic-communication)
### [Section 3: Change units with interactions](Section-3-Change-units-with-interactions)
### [Section 4: Work with lists for forecast](Section-4-Work-with-lists-for-forecast)
### [Section 5: Work with lists for weather alerts](Section-5-Work-with-lists-for-weather-alerts)
### [Section 6: Concurrent and sequential operations](Section-5-Concurrent-and-sequential-operations)
### [Section 7: Work with files and images](Section-6-Work-with-files-and-images)