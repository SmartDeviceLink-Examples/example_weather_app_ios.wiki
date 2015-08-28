# Section 2: Basic communication

The following steps show how basic RPCs work. This includes the most important requests called `Show`, `Speak`, `Alert`, `AddCommand` and the most important notification, `OnHMIStatus`. The request `RegisterAppInterface` has been used already in the previous steps. One step will show how to get head unit information from the response of `RegisterAppInterface` and the use of `ChangeRegistration`.

If you want to see the result of this section, please feel free to check out the changes to the project. Still you may not come around going through step 1 of section 1 to create the SmartDeviceLink SDK.

```
$ git checkout section-2
```

## Step 1: Send a welcome message

The app can now connect to the head unit and handles the lock screen properly. Now the app should welcome the user. First, we need a method that sends a Show and a Speak RPC for the welcome message. We should enable the app to send the Speak request only if desired. This way we can use this method for different use cases. Later in this tutorial we will call this method multiple times and we don't want to hear this welcome prompt all the time.

```objc
// file SmartDeviceLinkService.m

- (void)sendWelcomeMessageWithSpeak:(BOOL)withSpeak {
  SDLShow *show = [[SDLShow alloc] init];
  [show setMainField1:@"Welcome to"];
  [show setMainField2:@"MobileWeather"];
  [show setMainField3:@""];
  [show setMainField4:@""];
  [show setAlignment:[SDLTextAlignment CENTERED]];
  [self sendRequest:show];

  if (withSpeak) {
    SDLSpeak *speak = [[SDLSpeak alloc] init];
    [speak setTtsChunks:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Welcome to MobileWeather"]];
    [self sendRequest:speak];
  }
}
```

Before we call this method and start sending a welcome message to the head unit we must ensure to identify when the app gets started by the user. This can be done by using the `OnHMIStatus` notification. This notification informs the app about the current system context, the audio streaming state and about the HMI level on the head unit. When your app receives the HMI level FULL you know that the app is visible on the screen of the head unit. When receiving the HMI level FULL for the first time you know that the app was started by the user. To identify the first time notification add a Boolean property to the service class set to YES when receiving the first time the HMI level FULL and set to NO when setting up a proxy object.

```objc
// file SmartDeviceLinkService.m

@interface SmartDeviceLinkService () <SDLProxyListener>
@property SDLProxy proxy;
...
@property BOOL isFirstTimeHmiFull;
@end
...
- (void)resetProperties {
  ...
  [self setIsFirstTimeHmiFull:NO];
}
...
- (void)onOnHMIStatus:(SDLOnHMIStatus *)notification {
  SDLHMILevel *hmiLevel = [notification hmiLevel];
  // check current HMI level of the app
  if ([[SDLHMILevel FULL] isEqual:hmiLevel]) {
    if ([self isFirstTimeHmiFull] == NO) {
      [self setIsFirstTimeHmiFull:YES];
      // the app is just started by the user. Send everything needed to be done once
      [self sendWelcomeMessageWithSpeak:YES];
    }
  }
}
```

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.1
```

## Step 2: Show current weather conditions

The previous step was using a Show and Speak request in a very simple way. Now we will try to show a more realistic use case. For a weather app it is very important to show the current weather conditions. To do this we will create a new method to show the weather conditions by using a Show and a Speak request. In case the app has not received any data we use the Alert request to present a popup on the head unit explaining this.

```objc
// file SmartDeviceLinkService.m

#import "WeatherDataManager.h"

- (void)sendWeatherConditions:(WeatherConditions *)conditions withSpeak:(BOOL)withSpeak {
...
}
```

First we will check if weather conditions exist. Then we directly start with finding out what units we need based on the user settings.

```objc
  if (conditions != nil) {
    // use these types for unit conversion
    UnitPercentageType percentageType = UnitPercentageDefault;
    UnitTemperatureType temperatureType = UnitTemperatureCelsius;
    UnitSpeedType speedType = UnitSpeedMeterSecond;

    if ([[WeatherDataManager sharedManager] unit] == UnitTypeMetric) {
      temperatureType = UnitTemperatureCelsius;
      speedType = UnitSpeedKiloMeterHour;
    }
    else if ([[WeatherDataManager sharedManager] unit] == UnitTypeImperial) {
      temperatureType = UnitTemperatureFahrenheit;
      speedType = UnitSpeedMileHour;
    }
```

Based on the settings we will use the proper units to be shown to the user. Now we can start to create the Show request that will show the current conditions in the first line. The second line will be used if available and filled with the temperature, humidity and the wind speed. At the end we just send this show request to the head unit.

```objc
    SDLShow *showRequest = [[SDLShow alloc] init];
    [showRequest setMainField1:[conditions conditionTitle]];
    [showRequest setMainField2:@""];
    [showRequest setMainField3:@""];
    [showRequest setMainField4:@""];

    if ([self textFieldsAvailable] >= 2) {
      NSString *weathercondition = [NSString stringWithFormat:@"%@ %@ %@",
        [[conditions temperature] stringValueForUnit:temperatureType shortened:YES],
        [[conditions humidity] stringValueForUnit:percentageType shortened:YES],
        [[conditions windSpeed] stringValueForUnit:speedType shortened:YES]];

      [showRequest setMainField2:weathercondition];
    }
    [self sendRequest:showRequest];
```

We should also use the Speak request to make use of the voice engine. This Speak request will speak out the current weather conditions in a full sentence.

```objc
    if (withSpeak) {
      SDLSpeak *speakRequest = [[SDLSpeak alloc] init];
      SDLTTSChunk *chunk = [[SDLTTSChunk alloc] init];
      [chunk setType:[SDLSpeechCapabilities TEXT]];
      [chunk setText:[NSString stringWithFormat:
         @"Currently it is %@, and %@, with %@ humidity and %@ precipitation chance.",
         [conditions conditionTitle],
         [[conditions temperature] stringValueForUnit:temperatureType shortened:NO],
         [[conditions humidity] stringValueForUnit:percentageType shortened:NO],
         [[conditions windSpeed] stringValueForUnit:speedType shortened:NO]]];

      [speakRequest setTtsChunks:[NSMutableArray arrayWithObject:chunk]];
      [self sendRequest:speakRequest];
    }
  }
```

At the end in case weather conditions does not exist we will send an Alert request to explain that weather conditions are not available.

```objc
  else {
    SDLAlert  *alertRequest = [[SDLAlert alloc] init];
    [alertRequest setAlertText1:@"Weather conditions"];
    [alertRequest setAlertText2:@"not available"];
    [alertRequest setTtsChunks:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Current weather conditions not available"]];
    [self sendRequest:alertRequest];
  }
```

Done. The method can now show and read out the current weather conditions. We don't have any place to call the method right now. The next step will provide a voice command to perform this operation.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.2
```

## Step 3: Use voice commands

In SmartDeviceLink, voice commands are the most important way to give the user the option to control the app through the head unit. Voice commands will be used inside an in-app menu and are accessible through the voice engine. All voice commands can be used by the user by pressing the push-to-talk button.

In this step, MobileWeather will provide voice commands to show the current conditions. This voice command will be added right after the welcome message has been sent.

```objc
// file SmartDeviceLinkService.m

#define CMDID_SHOW_WEATHER_CONDITIONS 101
...
- (void)onOnHMIStatus:(SDLOnHMIStatus*)notification {
...
      [self sendWelcomeMessage];
      [self sendWeatherVoiceCommands];
...
}

- (void)sendWeatherVoiceCommands {
  SDLAddCommand *request = nil;
  SDLMenuParams *menuparams = nil;

  menuparams = [[SDLMenuParams alloc] init];
  [menuparams setMenuName:@"Current conditions"];
  [menuparams setPosition:@(1)];
  request = [[SDLAddCommand alloc] init];
  [request setMenuParams:menuparams];
  [request setCmdID:@(CMDID_SHOW_WEATHER_CONDITIONS)];
  [request setVrCommands:[NSMutableArray arrayWithObjects:
     @"Conditions", @"Current conditions", @"Show current conditions", nil]];
  [self sendRequest:request];
}
```

The example above shows the request to add the voice command for "current conditions". This request contains menu parameters that are used to list the command in the in-app menu. An array of VR (voice recognition) commands gives the user a list of possible options what to say. When the user presses the PTT button he can say "show current conditions", "current conditions" or just "conditions". The head unit will detect the voice command and return this as a notification to the app by using the specified command ID.

```objc
// file SmartDeviceLinkService.m

- (void)onCommmand:(SDLOnCommand *)notification {
  WeatherDataManager *manager = [WeatherDataManager sharedManager];
  NSInteger command = [[notification cmdID] integerValue];
  switch (command) {
    case CMDID_SHOW_WEATHER_CONDITIONS: {
      // the user has performed the voice command to see the current conditions.
      [self sendWeatherConditions:[manager weatherConditions] withSpeak:YES];
      break;
    }
  }
}
```

The command ID is used to return back to the app when a voice command was performed. The notification contains more information e.g. how the user performed the command, either via voice or through the in-app menu. To avoid magic numbers in your implementation it is recommended to name these IDs somewhere e.g. by using defines or constant variables.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.3
```

## Step 4: Use hard buttons

Hard buttons are buttons that are available on the control panel on the head unit. An app can subscribe to these buttons so they receive notifications when the user presses these buttons. An app can only subscribe to named buttons like OK, the preset buttons (0-9) or seek left and right in case of a media app. We will demonstrate how to subscribe to the PRESET_1 button and we will repeat the call of the weather conditions.

Future steps will add more type of weather data like daily or hourly forecasts so let's create a method to repeat the weather condition. Later in this tutorial we will add other types of weather data to be repeated.

```objc
// file SmartDeviceLinkService.m

- (void)repeatWeatherInformation {
  WeatherDataManager *manager = [WeatherDataManager sharedManager];
  // later in this tutorial we will add forecasts etc.
  [self sendWeatherConditions:[manager weatherConditions] withSpeak:YES];
}
```

Now we should create a method to subscribe to the button.

```objc
// file SmartDeviceLinkService.m

- (void)subscribeRepeatButton {
  SDLSubscribeButton *request = [[SDLSubscribeButton alloc] init];
  [request setButtonName:[SDLButtonName PRESET_1]];
  [self sendRequest:request];
}
```

This is it already. Call this method on app startup on the head unit.

```objc
// file SmartDeviceLinkService.m

- (void)onOnHMIStatus:(SDLOnHMIStatus*)notification {
...
      [self sendWelcomeMessage];
      [self sendWeatherVoiceCommands];
      [self subscribeRepeatButton];
...
}
```

Now every time the user presses this button your app receives an `OnButtonPress` notification but currently nothing will happen. We must detect inside this notification that this button was pressed and call the repeat method.

```objc
// file SmartDeviceLinkService.m

- (void)onOnButtonPress:(SDLOnButtonPress *)notification {
  if ([[SDLButtonName PRESET_1] isEqual:[notification buttonName]]) {
    [self repeatWeatherInformation];
  }
}
```

It's done. Now the current weather conditions will be repeated when this button is pressed.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.4
```

## Step 5: Use soft buttons

Soft buttons are a very good way to provide key features of the app accessible very fast in your app. Soft buttons can be added to a Show request to be shown usually at the bottom of the screen. Alerts support soft buttons, too. This way you can show a popup to the user to make a specific decision on a short question. This step will add a soft button to the screen to make it easy to show the current weather conditions.

```objc
// file SmartDeviceLinkService.m

#define BTNID_SHOW_WEATHER_CONDITIONS 201

- (NSMutableArray *)buildDefaultSoftButtons {
  NSMutableArray *buttons = nil;

  if ([self softButtonsAvailable] > 0) {
    buttons = [NSMutableArray array];

    SDLSoftButton * button = [[SDLSoftButton alloc] init];
    [button setSoftButtonID:@(BTNID_SHOW_WEATHER_CONDITIONS)];
    [button setText:@"Weather"];
    [button setType:[SDLSoftButtonType TEXT]];
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]];
    [buttons addObject:button];
  }

  return buttons;
}
```

This method can now be used for the Show requests of the welcome message and for the current weather conditions.

```objc
// file SmartDeviceLinkService.m

- (void)sendWelcomeMessage {
  SDLShow *show = [[SDLShow alloc] init];
  [show setSoftButtons:[self buildDefaultSoftButtons]];
...
}
...
- (void)sendWeatherConditions:(WeatherConditions *)conditions withSpeak:(BOOL)withSpeak {
...
  SDLShow *showRequest = [[SDLShow alloc] init];
  [showRequest setSoftButtons:[self buildDefaultSoftButtons]];
...
}
```

This example code will build an array of soft buttons based on the head unit variant. If no soft buttons are available it will return nothing. This way the code is still compatible to older head units. Currently the app offers only soft button that will be used in the welcome message and to show current conditions. All future steps will modify the list of soft buttons in the repository but will not be mentioned again in this tutorial.

To react on a button press your app receives an `OnButtonPress` notification. Add the notification method and put in the call to show the current weather conditions.

```objc
// file SmartDeviceLinkService.m

- (void)onOnButtonPress:(SDLOnButtonPress *)notification {
  WeatherDataManager *manager = [WeatherDataManager sharedManager];

  if ([SDLButtonName PRESET_1] isEqual[notification buttonName]]) {
    [self repeatWeatherInformation];
  } else if ([[SDLButtonName CUSTOM_BUTTON] isEqual:[notification buttonName]]) {
    NSUInteger command = [[notification customButtonID] unsignedIntegerValue];
    switch (command) {
      case BTNID_SHOW_WEATHER_CONDITIONS: {
        [self sendWeatherConditions:[manager weatherConditions] withSpeak:YES];
        break;
      }
    }
  }
}
```

First we need to check out if a soft button (custom button) was pressed. Then we fetch the button id and try to find out what command to perform. If the button for current conditions was pressed we send the weather conditions to the head unit.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.6
```

## Step 6: Set global properties

At any time the user can say "help" to get needed information to work with your app. This also applies when the user says nothing. SmartDeviceLink solves this by providing help prompts and timeout prompts. These two prompts are used when the user presses the push-to-talk (PTT) button. The user will then get access to the apps help menu that an app can modify by using the RPC called SetGlobalProperties.

In most cases it is sufficient to prompt the list of voice commands and give guidance what the most important commands do. Additionally you can list the most important voice commands on the head unit. Currently the app offers only one voice command that will be set to the global properties in this step. All future steps will modify the global properties in the repository but will not be mentioned again in this tutorial.

```objc
// file SmartDeviceLinkService.m

- (void)sendDefaultGlobalProperties {
    SDLSetGlobalProperties *request = [[SDLSetGlobalProperties alloc] init];
    NSMutableArray *prompts = [NSMutableArray array];
    NSMutableArray *helpitems = [NSMutableArray array];
    SDLVRHelpItem *helpitem;

    helpitem = [[SDLVRHelpItem alloc] init];
    [helpitem setPosition:@(1)];
    [helpitem setText:@"Current conditions"];
    [helpitems addObject:helpitem];
    [prompts addObject:@"Show current conditions"];

    NSString *promptstring = [prompts componentsJoinedByString:@","];

    [request setHelpPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:promptstring]];
    [request setTimeoutPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:promptstring]];
    [request setVrHelpTitle:@"MobileWeather"];
    [request setVrHelp:helpitems];

    [self sendRequest:request];
}
```

The head unit will use this information to prepare a help prompt, a timeout prompt and a list of VR help items.

In this example it is done very simple as help prompt and timeout prompt are created by a simple string using the TTS chunk factory. The prompts are added to a voice template in the configured language of the head unit. For English the template is "You can say {prompt}, help or cancel". In this example the complete prompts will be "You can say Current conditions, help or cancel".

The VR help items will be listed on the screen of the head unit. These help items will immediately visible on the screen when the user presses PTT while the app is in foreground on the head unit.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.6
```

## Step 7: Push notifications for weather alerts

In this step of the tutorial, we will add push notification like popups to inform the user about weather alerts e.g. a blizzard.

Push notifications can be shown while the app is in foreground or background HMI level. This means that the app was started on the head unit but another app is in foreground or the head unit is playing radio or CD. We need to remember the current HMI level of the app. In addition the app must remember what weather alerts are known to the user. These two properties can be added similar to the proxy property.

```objc
// file SmartDeviceLinkService.m

@interface SmartDeviceLinkService () <SDLProxyListener>
...
@property NSMutableSet *currentKnownAlerts;
@property SDLHMILevel *currentHMILevel;
@end
...
- (void)resetProperties {
  ...
  [self setCurrentKnownAlerts:[NSMutableSet set]];
  [self setCurrentHMILevel:nil];
}
...
- (void)onOnHMIStatus:(SDLOnHMIStatus *)notification {
  [self setCurrentHMILevel:[notification hmiLevel]];
  ...
}
```

These two new properties will remember the current HMI level and all weather alerts that have been visible to the user already. The app uses local notifications to distribute updates to the weather data including weather alerts. To receive and handle weather alerts we need a new method.

```objc
// file SmartDeviceLinkService.m

- (void)handleWeatherDataUpdate:(NSNotification *)notification {
...
}
```

First of all push notifications will only work in the HMI levels FULL, LIMITED and BACKGROUND. HMI level NONE means the app is not started on the head unit. Therefore, we are not allowed to send them. Following code will stop if the HMI level is NONE.

```objc
  // move forward only if HMI level is not NONE
  SDLHMILevel *hmiLevel = [self currentHMILevel];
  if ([[SDLHMILevel NONE] isEqual:hmiLevel]) {
    return;
  }
```

Next, we need to fetch the current weather alerts from the data update. We only need to move forward if the current data contains weather alerts.

```objc
  // get alerts and move forward if the array is not empty
  NSArray *alerts = [[notification userInfo] objectForKey:@"alerts"];
  if (alerts == nil && [alerts count] == 0) {
    return;
  }
```

Now we have a list of current alerts and known alerts. We now need a list of unknown alerts. This can be done very simple by using the set collections. As before we don't need to move forward if we don't have unknown alerts.

```objc
  // get copies of mutable sets for known and unknown weather alerts
  NSMutableSet *known = [NSMutableSet setWithSet:[self currentKnownAlerts]];
  NSMutableSet *unknown = [NSMutableSet setWithArray:alerts];
  // remove all alerts already known
  [unknown minusSet:known];
  // move forward only if we have unknown weather alerts
  if ([unknown count] == 0) {
    return;
  }
```

We can now start to prepare push notifications for weather alerts. A weather alert should be presented to the user on the display and by using the voice engine. The expiration date of the weather alert is very important for the user. We need to format this date to be used for the display and for the voice engine. We will use date formatters for show and speak. The first date formatter is used to represent the date on the head unit display. The other date formatter is used for the voice engine. For English "07/4 11 am" will be shown on the screen and "4th of July, 11 am" be spoken out through the voice engine.

```objc
  NSDateFormatter *formatterShow = [[NSDateFormatter alloc] init];
  [formatterShow setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
  [formatterShow setLocale:[[self localization] locale]];
  [formatterShow setDateFormat:@"MM/d h a"];

  NSDateFormatter *formatterSpeak = [[NSDateFormatter alloc] init];
  [formatterSpeak setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
  [formatterSpeak setLocale:[[self localization] locale]];
  [formatterSpeak setDateFormat:@"d. 'of' MMMM, h a"];
```

Mostly there is one weather alert around. In this example, we will use the most recent weather alert and present this to the user.

```objc
  NSSortDescriptor *sorter = [NSSortDescriptor
                              sortDescriptorWithKey:@"dateExpires"
                                          ascending:NO];
  NSArray *unknownSorted = [unknown sortedArrayUsingDescriptors:@[sorter]];
  // get the latest alert and show this one
  Alert *alert = [unknownSorted lastObject];
```

The weather alert is now fetched. We can now create the text-to-speech (TTS) chunk and the alert request. The TTS chunk will use the date formatter for speak. The alert request will get the TTS chunk and two lines of text. The first line will be the alert title. The second line will use the expiration date with the date formatter for the display. At the

```objc
  NSString *chunk = [NSString stringWithFormat:@"%@ until %@",
                 [alert alertTitle], [formatterSpeak stringFromDate:[alert dateExpires]]];
  NSMutableArray *chunks = [SDLTTSChunkFactory buildTTSChunksFromSimple:chunk];

  // create an alert request
  SDLAlert *request = [[SDLAlert alloc] init];
  [request setAlertText1:[alert alertTitle]];
  [request setAlertText2:[formatterShow stringFromDate:[alert dateExpires]]];
  [request setTtsChunks:chunks];
```

At the end we only need to send this request and add the weather alert to the list of known alerts.

```objc
  [self sendRequest:request];
  [[self currentKnownAlerts] addObject:alert];
```

This alert will now be visible on the screen. But this method is not called at any place. We should add an observer when new data is received to call this method.

```objc
// file SmartDeviceLinkService.m

- (void)onProxyOpened {
  [[NSNotificationCenter defaultCenter]
             addObserver:self
                selector:@selector(handleWeatherDataUpdate:)
                    name:MobileWeatherDataUpdatedNotification
                  object:nil];
...
}
- (void)onProxyClosed {
  [[NSNotificationCenter defaultCenter]
          removeObserver:self
                    name:MobileWeatherDataUpdatedNotification
                  object:nil];
...
}
```

While the app is connected to the head unit and the proxy is opened the push notifications will be performed.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-2.7
```
