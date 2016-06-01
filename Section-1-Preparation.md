The following steps will show you how to integrate the SmartDeviceLink SDK with your app, including the project configuration and the code needed to register your app with the head unit. These steps are mandatory for all apps.

If you want to see the resulting code for this section, use:

```
$ git checkout section-1
```

## Step 1: Integrate SmartDeviceLink SDK

In order for your app to communicate with the vehicle you need to add the SmartDeviceLink SDK to your project, and you have multiple options for doing so.

- CocoaPods
- Manually compile

### Use CocoaPods

1. Make sure you don’t have MobileWeather opened in Xcode.

2. Open the terminal app on your Mac.
3. In the terminal, install or update to the latest version of Cocoapods.

  ```
  $ sudo gem install cocoapods
  ```

4. Navigate to the root directory of the mobile weather project, then make sure your current folder contains the MobileWeather.xcodeproj file.

  ```
  $ cd sdlmobile_ios_mobileweather_tutorial
  $ ls
  MobileWeather     MobileWeather.xcodeproj
  ```

5. Create a new Podfile.

  ```
  $ pod init
  ```

6. In the Podfile, add 

  ```
  target 'MobileWeather' do
  pod 'SmartDeviceLink-iOS',  '~> 4.1.0'
  end
  ```
to the project's target. It will cause CocoaPods to use the latest 4.1.x version of the SmartDeviceLink framework.

7. Install CocoaPods and the SDK to the project. CocoaPods will create a new workspace. This workspace will contain the original project and a Pods project.

  ```
  $ pod install
  $ ls
  MobileWeather            MobileWeather.xcworkspace  Podfile.lock
  MobileWeather.xcodeproj  Podfile                    Pods
  ```

8. Open the new workspace

  ```
  $ open MobileWeather.xcworkspace
  ```

CocoaPods has now downloaded the SmartDeviceLink SDK and configured the MobileWeather project.

### Manually compile

This tutorial uses CocoaPods to build the SmartDeviceLink SDK. If you wish, you can also download the project or clone the repository from https://github.com/smartdevicelink/sdl_ios to manually build a dynamic framework of the SDK. Once you have built the SmartDeviceLink framework, copy it to the root folder of the MobileWeather project.

Follow these steps to add the SDK to your project:

1. Go to the “Build Phases” tab of the project
2. Open “Link Binary With Libraries” and select `ExternalAccessory.framework`, then add `SmartDeviceLink.framework`
3. Open “Embed Frameworks” and select `SmartDeviceLink.framework`

To see the result of this step:

```
$ git checkout step-1.1
```

## Step 2: Update project info

After integrating the SDK, you need to add a few settings to the project Info.plist file. Add the external accessories background mode and the following protocols, which your app can use to communicate with the head unit.
```
com.smartdevicelink.prot(0-29)
```
and if you want to support legacy versions of AppLink please add
```
com.ford.sync.prot0
```

The SDK and the vehicle will use one of these protocols for communication, allowing up to 30 apps to connect to the vehicle at one time. See below the changes to the Info.plist file in XML representation:

```xml
<key>UIBackgroundModes</key>
<array>
  <string>external-accessory</string>
  ...
</array>
<key>UISupportedExternalAccessoryProtocols</key>
<array>
  <string>com.ford.sync.prot0</string>
  <string>com.smartdevicelink.prot0</string>
  <string>com.smartdevicelink.prot1</string>
  <string>com.smartdevicelink.prot2</string>
  <string>com.smartdevicelink.prot3</string>
  <string>com.smartdevicelink.prot4</string>
  <string>com.smartdevicelink.prot5</string>
  <string>com.smartdevicelink.prot6</string>
  <string>com.smartdevicelink.prot7</string>
  <string>com.smartdevicelink.prot8</string>
  <string>com.smartdevicelink.prot9</string>
  <string>com.smartdevicelink.prot10</string>
  <string>com.smartdevicelink.prot11</string>
  <string>com.smartdevicelink.prot12</string>
  <string>com.smartdevicelink.prot13</string>
  <string>com.smartdevicelink.prot14</string>
  <string>com.smartdevicelink.prot15</string>
  <string>com.smartdevicelink.prot16</string>
  <string>com.smartdevicelink.prot17</string>
  <string>com.smartdevicelink.prot18</string>
  <string>com.smartdevicelink.prot19</string>
  <string>com.smartdevicelink.prot20</string>
  <string>com.smartdevicelink.prot21</string>
  <string>com.smartdevicelink.prot22</string>
  <string>com.smartdevicelink.prot23</string>
  <string>com.smartdevicelink.prot24</string>
  <string>com.smartdevicelink.prot25</string>
  <string>com.smartdevicelink.prot26</string>
  <string>com.smartdevicelink.prot27</string>
  <string>com.smartdevicelink.prot28</string>
  <string>com.smartdevicelink.prot29</string>
</array>
```

To see the result of this step:

```
$ git checkout step-1.2
```

## Step 3: Create SmartDeviceLinkService class

The communication between your app and the vehicle works asynchronously using RPCs (remote procedure calls). Your app sends requests and receives responses to fetch information or to manipulate the behavior of the vehicles head unit. In addition to requests and responses, your app will receive notifications when the driver has triggered a specific event, e.g. a button press or a change in vehicle status.

The class `SDLProxy` will handle the communication and provide methods to send requests to the head unit. The proxy needs an object that implements the `SDLProxyListener`. This listener must contain all the methods used to forward the responses and notifications to your app.

### The SmartDeviceLinkService class

Your app must not have multiple instances of the proxy. To ensure that your app will have only one active connection to the head unit you should implement the singleton pattern for a class called `SmartDeviceLinkService`. This class must implement the proxy listener and handle the lifecycle of the proxy object. This is how the class looks, including the required methods:

```objc
// file SmartDeviceLinkService.h

#import <Foundation/Foundation.h>

// public class definition
@interface SmartDeviceLinkService : NSObject
+ (instancetype)sharedService;
- (void)start;
- (void)stop;
@end
```

The following code shows the initial implementation of the class.

```objc
// file SmartDeviceLinkService.m

#import "SmartDeviceLinkService.h"
#import <SmartDeviceLink.h>

//private class definition
@interface SmartDeviceLinkService () <SDLProxyListener>
@property SDLProxy *proxy;
@end

// class implementation
@implementation SmartDeviceLinkService

+ (instancetype)sharedService {
  static id shared = nil;
  static dispatch_once_t token;
  dispatch_once(&token, ^{ shared = [[self alloc] init]; });
  return shared;
}

- (void)start {}
- (void)stop {}
- (void)onProxyClosed {}
- (void)onProxyOpened {}
- (void)onOnHMIStatus:(SDLOnHMIStatus *)notification {}
- (void)onOnDriverDistraction:(SDLOnDriverDistraction *)notification {}

@end
```

The SmartDeviceLinkService class must be able to handle the lifecycle of a proxy object. The proxy object will be held in a private property of the class. Later in this tutorial, we will add more properties.

### Proxy lifecycle

When the service is started, it must create and setup a proxy object. The method setupProxy creates a proxy object and sets it up to work with the head unit. It is recommended that you use the `SDLProxyFactory` class to create a proxy object. The basic build method of the factory will create a proxy object using the default transport type for external accessory. The proxy can also use a WIFI transport layer. WIFI is mostly used for head unit simulators, e.g. AppLink Emulator.

This code shows how to setup the proxy:

```objc
// file SmartDeviceLinkService.m

- (void)setupProxy {
  if ([self proxy] == nil) {
    // Create a proxy object by simply using the factory class.
    [self setProxy:[SDLProxyFactory buildSDLProxyWithListener:self]];
  }
}
```

A proxy object can only be used once for each connection to the head unit. When your phone gets disconnected from the head unit, you need to tear down the old proxy object. This code shows how to tear down the proxy:

```objc
// file SmartDeviceLinkService.m

- (void)teardownProxy {
  if ([self proxy] != nil) {
    [[self proxy] dispose];
    [self setProxy:nil];
  }
}
```

These two methods create or teardown the proxy. We should now call these methods in the right places. The proxy needs to be created when the service method “start” is called and destroyed when “stop” is called or the service has to be deallocated. A new proxy object has to be created when the phone gets disconnected from the head unit. Below you will see the methods to handle the proxy lifecycle:

```objc
// file SmartDeviceLinkService.m

- (void)dealloc {
  [self teardownProxy];
}

- (void)start {
  [self setupProxy];
}

- (void)stop {
  [self teardownProxy];
}

- (void)onProxyClosed {
  [self teardownProxy];
  [self setupProxy];
}
```

### Requests and the correlation ID

Before starting any communication, we should add two more methods to the service class. By default, every request must have a correlation ID. This correlation ID can be used to identify a response to a specific request you sent to the head unit. In most cases, you don’t need to verify the correlation ID. For this reason, you can shrink your code by writing your own send method. This method handles the need for a correlation ID and still offers the ability to set a correlation ID manually. The following code shows a method called “nextCorrelationID” and “sendRequest” implemented inside of the service:

```objc
// file SmartDeviceLinkService.m

- (NSNumber *)nextCorrelationID {
    static UInt32 correlation = 0;
    correlation = (correlation + 1) % UINT32_MAX;
    return @(correlation);
}

- (void)sendRequest:(SDLRPCRequest *)request {
    if ([request correlationID] == nil) {
        [request setCorrelationID:[self nextCorrelationID]];
    }

    [[self proxy] sendRPC:request];
}
```

### App registration

The next step is to register the app with the vehicle's head unit. All apps must register on the head unit and provide information like the app name. The following code shows how to build the `RegisterAppInterface` request manually and when to send it:

```objc
// file SmartDeviceLinkService.m

- (void)onProxyOpened {
  [self registerApplicationInterface];
}

- (void)registerApplicationInterface {
  SDLRegisterAppInterface *request = [[SDLRegisterAppInterface alloc] init];
  [request setAppName:@"MobileWeather"];
  [request setAppID:@"330533107"];
  [request setIsMediaApplication:@(NO)];
  [request setLanguageDesired:[SDLLanguage EN_US]];
  [request setHmiDisplayLanguageDesired:[SDLLanguage EN_US]];
  SDLSyncMsgVersion *version = [[SDLSyncMsgVersion alloc] init];
  [version setMajorVersion:@(1)];
  [version setMinorVersion:@(0)];
  [request setSyncMsgVersion:version];

  [self sendRequest:request];
}
```

You can see that MobileWeather will register with the same app name and uses a specific app id. This unique id is mandatory to give apps special permissions, e.g. access to vehicle data. To obtain an app id please contact the connectivity team of your desired vehicle manufacturer. For Ford SYNC please get in contact by visiting https://developer.ford.com/.

### Service lifecycle

The service class is ready to connect and register with the head unit. We should now get the service class started. The best time to do this is when the app is started on the phone. Import the service header file in the `AppDelegate` class and start the service.

```objc
// file AppDelegate.m

#import "SmartDeviceLinkService.h"
...
// class implementation
@implementation AppDelegate
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
...
  [[SmartDeviceLinkService sharedService] start];
...
  return YES;
}
@end
```

When connecting your phone to the head unit over USB you should see the app listed. We can now move forward to the next steps.

To see the result of this step:

```
$ git checkout step-1.3
```

## Step 4: Manage lock screen requirements

This step will focus on the lock screen implementation, which is required for all SmartDeviceLink enabled apps.

A lock screen is required on the mobile device whenever your application is connected to and running on the head unit and the vehicle is in motion. The lock screen will remove the ability for the user to interact with the app on the phone. Instead, the user should use the voice commands and control panel of the vehicle head unit.  More details can be found in the “Lock screen” section of the developer guide or under https://developer.ford.com/pages/develop.

### Lock screen view

We must now create a view that will replace the view of your app. To create the view we use the Interface Builder. This way we can leave the app as is and not touch any existing storyboard or view. First, create a new file called LockScreen.xib. Using the interface builder, add the logo of SmartDeviceLink. Don’t forget to set the file's responder to a `UIViewController` and connect your new view to the corresponding view of the controller. You can also create a custom view controller if you want to customize the view programmatically.

### Lock screen management

After the view is made, we need to manage the lock screen. To do this we need two local notifications that will be performed by the `SmartDeviceLinkService` and which the `AppDelegate` will observe. MobileWeather uses notifications for many cases and already contains a Notifications file. Add these two notifications to the existing files.

```objc
// file Notifications.h
...
NSString * const SDLRequestsLockScreenNotification;
NSString * const SDLRequestsUnlockScreenNotification;
```

And the implementation:

```objc
// file Notifications.m
...
NSString * const SDLRequestsLockScreenNotification =
  @"SDLRequestsLockScreenNotification";
NSString * const SDLRequestsUnlockScreenNotification =
  @"SDLRequestsUnlockScreenNotification";
```

The `AppDelegate` class owns the app window that we use and replaces its root view controller. Add two properties to hold instance view controllers. One should hold the view controller of the original app e.g. coming from a storyboard and the other should hold an instance of the view controller managing the lock screen.

```objc
// file AppDelegate.m

@interface AppDelegate ()
@property UIViewController *mainViewController;
@property UIViewController *lockScreenViewController;
@end
```

Now add two methods to swap these view controllers. We will use these two methods through the notification center so add the notification parameter, too.

```objc
// file AppDelegate.m

@implementation AppDelegate

- (void)lockScreen:(NSNotification *)notification {
  @synchronized (self) {
    UIViewController *root = [[self window] rootViewController];
    // Display the lock screen if it is not presented already.
    if ([root isEqual:[self lockScreenViewController]] == NO) {
      [[self window] setRootViewController:[self lockScreenViewController]];
    }
  }
}

- (void)unlockScreen:(NSNotification *)notification {
  @synchronized (self) {
    UIViewController *root = [[self window] rootViewController];
    // Display the regular screen if it is not presented already.
    if ([root isEqual:[self mainViewController]] == NO) {
      [[self window] setRootViewController:[self mainViewController]];
    }
  }
}
```

To get these methods to work we first need to get the view controller objects. The main view controller will be created automatically as the storyboard is configured in the app settings. The view controller managing the lock screen will be created manually by specifying the name of the interface build file.

To call the methods we will use local notifications, so we need to add observers for them.

```objc
// file AppDelegate.m

- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
...
  [self setMainViewController:[[self window] rootViewController]];
  [self setLockScreenViewController:[[UIViewController alloc]
    initWithNibName:@"LockScreen" bundle:[NSBundle mainBundle]]];  

  // Add observer to lock screen notifications
  NSNotificationCenter *center = [NSNotificationCenter defaultCenter];
  [center addObserver:self
             selector:@selector(lockScreen:)
                 name:SDLRequestsLockScreenNotification
               object:nil];

  [center addObserver:self
             selector:@selector(unlockScreen:)
                 name:SDLRequestsUnlockScreenNotification
               object:nil];

  // Start the services
  [[SmartDeviceLinkService sharedService] start];
...
}
```

Right now, everything is prepared to switch to the root view controller of the apps window. Two methods are observing for notifications to come in to lock or unlock the screen. The last thing we need to do is post these notifications at the right place.

### Lock screen notification

We now have methods to manage the lock screen by using notifications. We post these when the head unit sends lock screen notifications. In the OnLockScreenStatus notification, add the following code:

```objc
// file SmartDeviceLinkService.m

- (void)onOnLockScreenNotification:(SDLOnLockScreenStatus *)notification {
  SDLLockScreenStatus *status = [notification lockScreenStatus];
  NSNotificationCenter *center = [NSNotificationCenter defaultCenter];

  // REQUIRED: The app must now show a lock screen.
  // OPTIONAL: The app can now optionally show a lock screen.
  // OFF: The app must not have a lock screen anymore.

  if ([[SDLLockScreenStatus REQUIRED] isEqual:status]) {
    [center postNotificationName:SDLRequestsLockScreenNotification object:self];
  } else if ([[SDLLockScreenStatus OPTIONAL] isEqual:status]) {
    [center postNotificationName:SDLRequestsUnlockScreenNotification object:self];
  } else {
    [center postNotificationName:SDLRequestsUnlockScreenNotification object:self];
  }
}
```

When the head unit tells the app to manage the lock screen, this code posts the lock screen notifications. The lock screen can have the following cases/states:

* **REQUIRED:** The lock screen is required in certain circumstances, e.g. when the app is started on the head unit and the vehicle is in motion. The user must not use the phone to control your app when the vehicle is in motion. For this reason, the lock screen is required in this case.
* **OPTIONAL:** The lock screen can be visible (but is not required) when the app is started and the vehicle is not in motion. In some cases, it can be helpful for the app to avoid having both the phone UI and the head unit view available to the user, e.g. showing a playlist on the head unit while editing it on the phone at the same time.
* **OFF:** The lock screen must be removed when the phone is disconnected or the app is no longer available on the head unit. The user can close the app on the head unit or turn off the vehicle.

To see the result of this step:

```
$ git checkout step-1.4
```

## Step 5: Work with different head unit variants

Before we get started with basic communication, we should prepare the app to work with different head unit variants. The response to RegisterAppInterface gives us a lot of information about the head unit.

The head unit's response provides information about the display type, text fields, graphic support, templates and many more. This step will show you how to find out if graphics can be shown, along with how many text fields and how many soft buttons can be used by the app. In addition, we will save the list of available templates.

```objc
// file SmartDeviceLinkService.m

@interface SmartDeviceLinkService () <SDLProxyListener>
@property SDLProxy *proxy;
@property BOOL graphicsAvailable;
@property NSUInteger textFieldsAvailable;
@property NSUInteger softButtonsAvailable;
@property NSArray *templatesAvailable;
@end
...
- (void)resetProperties {
  [self setGraphicsAvailable:NO];
  [self setTextFieldsAvailable:0];
  [self setSoftButtonsAvailable:0];
  [self setTemplatesAvailable:nil];
}

- (void)setupProxy {
  if ([self proxy] == nil) {
    [self resetProperties];
    // Create a proxy object by simply using the factory class.
    [self setProxy:[SDLProxyFactory buildSDLProxyWithListener:self]];
  }
}
```

By now, we have the properties written that will hold the information about the head unit. To fill these properties with values we will use the response method of the `RegisterAppInterface` request.

```objc
// file SmartDeviceLinkService.m

- (void)onRegisterAppInterfaceResponse:(SDLRegisterAppInterfaceResponse *)response {
...
}
```

Set the property and find out if the head unit supports graphics.

```objc
  // are graphics supported?
  [self setGraphicsAvailable:[[[response displayCapabilities] graphicSupported] boolValue]];
```

In future steps we will use this property to set an app icon or to send an image of the weather condition. Now, we must find out the display type to know how many text fields and how many soft buttons are supported.

```objc
  // get the display type
  SDLDisplayType *display = [[response displayCapabilities] displayType];

  if ([[SDLDisplayType MFD3] isEqual:display] ||
      [[SDLDisplayType MFD4] isEqual:display] ||
      [[SDLDisplayType MFD5] isEqual:display]) {
    // MFDs can show 2 lines of text and 3 soft buttons
    [self setTextFieldsAvailable:2];
    [self setSoftButtonsAvailable:3];
  } else if ([[SDLDisplayType GEN3_8_INCH] isEqual:display]) {
    // SYNC3 can show 3 lines of text and 6 soft buttons
    [self setTextFieldsAvailable:3];
    [self setSoftButtonsAvailable:6];
  } else if ([[SDLDisplayType CID] isEqual:display]) {
    // CID can show 2 lines of text but no soft buttons
    [self setTextFieldsAvailable:2];
    [self setSoftButtonsAvailable:0];
  } else {
    // All other can show at minimum 1 line of text
    [self setTextFieldsAvailable:1];
    [self setSoftButtonsAvailable:0];
  }
```

Finally, we can identify what templates are available to the app. For this app, it's okay to just use the default non-media app layout.

```objc
  // get the available templates
  [self setTemplatesAvailable:[[response displayCapabilities] templatesAvailable]];

  // set the app display layout to the non-media template
  [self registerDisplayLayout:@"NON-MEDIA"];
```

Now we just need a method to send the request to set the display layout.

```objc
- (void)registerDisplayLayout:(NSString *)layout {
  if ([[self templatesAvailable] containsObject:layout]) {
    SDLSetDisplayLayout *request = [[SDLSetDisplayLayout alloc] init];
    [request setDisplayLayout:layout];
    [self sendRequest:request];
  }
}
```

This app uses the graphic support to show an icon indicating the weather condition. The display type will influence the amount of text displayed on the screen and how many soft buttons the app can use. The list of templates available on the screen is used immediately. MobileWeather sets the display layout to the non-media template, which provides enough space for text and a graphic space. Older displays do not support templates. For that reason, the new method will check if the desired layout exists.

To see the result of this step:

```
$ git checkout step-1.5
```

## Step 6: Work with localization

The previous step uses information coming from the head unit. In addition to display capabilities, you can get the configured language of the head unit. SmartDeviceLink differs between voice related language and display language. In most cases they are set to the same language, but it is possible for the language of the phone to differ from the language of the head unit. In that case, you must determine if your app is able to handle the head unit's language and, if so, send a `ChangeRegistration` request, which informs the head unit that the app can handle the head unit language. The app must also load the localization files based on the new languages. Instead of changing the language of the whole app, it is possible to create a new bundle and locale object based on the new language. The following code shows how to deal with `ChangeRegistration` and the head unit language.

```objc
// file SmartDeviceLinkService.m

#import "Localization.h"
#import "WeatherLanguage.h"

@interface SmartDeviceLinkService () <SDLProxyListener>
@property SDLProxy *proxy;
...
@property SDLLanguage *language;
@property Localization *localization;
@end
...
- (void)resetProperties {
  ...
  [self setLanguage:nil];
  [self setLocalization:nil];
}

- (void)onRegisterAppInterfaceResponse:(SDLRegisterAppInterfaceResponse *)response {
  ...
  [self setLanguage:[response language]];

  NSString *language = [[[response language] value] substringToIndex:2];
  NSString *region = [[[response language] value] substringFromIndex:3];
  [self setLocalization:[Localization localizationForLanguage:language forRegion:region]];

  // inform the app about language change to get new weather data
  WeatherLanguage *wlanguage = [WeatherLanguage elementWithValue:[language uppercaseString]];

  [[NSNotificationCenter defaultCenter] postNotificationName:MobileWeatherLanguageUpdateNotification object:self userInfo:@{ @"language" : wlanguage }];

  // send a change registration
  [self changeRegistration];

  // print out the app name for the language
  NSLog(@"%@", [[self localization] stringForKey:@"app.name"]);
}
```

The `ChangeRegistration` request will notify the head unit that the app can handle the language of the head unit.

```objc
// file SmartDeviceLinkService.m

- (void)changeRegistration {
  if ([self language] != nil && [self localization] != nil) {
    SDLChangeRegistration *request = [[SDLChangeRegistration alloc] init];
    [request setLanguage:[self language]];
    [request setHmiDisplayLanguage:[self language]];
    [self sendRequest:request];
  }
}
```

The app provides a Localization class that can load separate bundles and separate localization files. We will use a separate localization and leave the rest of the app untouched in its original phone language. Weather data must be reloaded in the new language.

The localization of every text for your vehicle integration can now be done by using the iOS specific localization files you already know. There is no need to create separate files in an unusual file format. Just continue to localize your strings in the known environment.

To access the localization use the following code with the desired key to use the head unit language.

```objc
[[self localization] stringForKey:@"key"]
```

The standard `NSLocalizedString` feature uses the phone language, and can still be used for the rest of your app.

All subsequent steps in this tutorial will be without localization but all commits of the repository will use localized string for a more detailed explanation of this localization.

To see the result of this step:

```
$ git checkout step-1.6
```