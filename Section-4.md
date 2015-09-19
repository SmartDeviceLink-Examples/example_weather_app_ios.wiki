# Section 4: Work with lists for forecast

Many apps want to show a list of results to the user. Usually an interaction choice set is a good solution when a user has to select an element from a list, but there are use cases where you want the user to do more with the list. Imagine you develop an app to play music in a playlist. The playlist can be seen as a list that contains audio files. The user should not pick an audio file instead the app should start playing with the first one and give features to skip through the list. This section of the tutorial will add daily and hourly forecasts and the list of weather alerts to the app. All of them can be seen as a list and the user will be able to skip through the days or hours of a forecast and through the list of weather alerts.

If you want to see the resulting code for this section, use:

```
$ git checkout section-4
```

## Step 1: Manage current information type

The methods we add over the next few steps will modify the list of available voice commands, global properties, soft buttons, choice sets and many more. In order to keep track of the current type of information presented to the user we need to know the current context displayed. This can be done by using a simple enumeration. MobileWeather provides a class called InfoType, which will be used to remember the current context displayed, the result list, and the index of the list currently shown on the head unit. This list and index will be used when showing forecast and weather alerts.

```objc
// file SmartDeviceLinkService.m

#import "InfoType.h"

@interface SmartDeviceLinkService () <SDLProxyListener>
...
@property InfoType *currentInfoType;
@property NSArray  *currentInfoTypeList;
@property NSInteger currentInfoTypeListIndex;
@end
...
- (void)resetProperties {
  ...
  [self setCurrentInfoType:nil];
  [self setCurrentInfoTypeList:nil];
  [self setCurrentInfoTypeListIndex:-1];
}
```

The properties are now available. We should set the current info type object when the welcome message and current weather conditions are shown on the screen.

```objc
// file SmartDeviceLinkService.m

- (void)sendWeatherConditions:(WeatherConditions *)conditions withSpeak:(BOOL)withSpeak {
  if (conditions != nil) {
    [self setCurrentInfoType:[InfoType WEATHER_CONDITIONS]];
  ...
}

- (void)sendWelcomeMessageWithSpeak:(BOOL)withSpeak {
  [self setCurrentInfoType:[InfoType NONE]];
  ...
}
```

The two other properties will stay unused until we add forecast and weather alerts in future steps. From legacy we should care about a few lines of code when repeating weather conditions. This method will be extended later in this section. For now we should surround the call of the current weather conditions only if they are currently presented on the screen. This way the app will not show current weather conditions when the welcome message or forecasts are shown on the screen.

```objc
- (void)repeatWeatherInformation {
    WeatherDataManager *manager = [WeatherDataManager sharedManager];
    
    if ([[InfoType WEATHER_CONDITIONS] isEqual:[self currentInfoType]]) {
        [self sendWeatherConditions:[manager weatherConditions] withSpeak:YES];
    }
}
```

To see the result of this step:

```
$ git checkout step-4.1
```

## Step 2: Manage voice commands for forecasts (Part 1)

Before starting to show forecasts on the screen, we need to manage the available voice commands. Right now, the app provides a voice command to show the current weather conditions and to change the units. We need to add a few more voice commands to enter the forecast feature.

```objc
#define CMDID_SHOW_DAILY_FORECAST  102
#define CMDID_SHOW_HOURLY_FORECAST 103
...
- (void)sendWeatherVoiceCommands {
  ...
  menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Daily forecast"];
  [menuparams setPosition:@(2)]; 
  request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_SHOW_DAILY_FORECAST)]; 
  [request setVrCommands:[NSMutableArray arrayWithObjects: 
     @"Daily", @"Daily forecast", @"Show daily forecast", nil]]; 
  [self sendRequest:request];

  menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Hourly forecast"];
  [menuparams setPosition:@(3)]; 
  request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_SHOW_HOURLY_FORECAST)]; 
  [request setVrCommands:[NSMutableArray arrayWithObjects: 
     @"Hourly", @"Hourly forecast", @"Show hourly forecast", nil]]; 
  [self sendRequest:request];
}
```

Now we have two more voice commands available on the head unit. Remember, these commands must be removed when a forecast command is executed. To do that we will add a method that deletes all these voice commands to make room for new ones.

```objc
// file SmartDeviceLinkService.m

- (void)deleteWeatherVoiceCommands {
  SDLDeleteCommand *request = nil;
    
  request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_SHOW_WEATHER_CONDITIONS)];
  [self sendRequest:request];
  
  request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_SHOW_DAILY_FORECAST)];
  [self sendRequest:request];
  
  request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_SHOW_HOURLY_FORECAST)];
  [self sendRequest:request];
}
```

Before we end up with no voice commands in our app, we should add a method to create voice commands when forecasts are presented.

```objc
// file SmartDeviceLinkService.m

#define CMDID_LIST_SHOW_LIST      113
#define CMDID_LIST_BACK           114
#define CMDID_LIST_HOURLY_NOW     115
#define CMDID_LIST_DAILY_TODAY    116
#define CMDID_LIST_DAILY_TOMORROW 117

- (void)sendListVoiceCommands:(InfoType *)infoType {
  SDLAddCommand *request;
  SDLMenuParams *menuparams;
  
  if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
    menuparams = [[SDLMenuParams alloc] init]; 
    [menuparams setMenuName:@"Show list"];
    [menuparams setPosition:@(3)]; 
    request = [[SDLAddCommand alloc] init]; 
    [request setMenuParams:menuparams]; 
    [request setCmdID:@(CMDID_LIST_SHOW_LIST)]; 
    [request setVrCommands:[NSMutableArray arrayWithObjects:@"List", @"Show list", nil]]; 
    [self sendRequest:request];
  }

  menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Back"];
  [menuparams setPosition:@(4)]; 
  request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_LIST_BACK)]; 
  [request setVrCommands:[NSMutableArray arrayWithObject:@"Back"]]; 
  [self sendRequest:request];
  
  if ([[InfoType HOURLY_FORECAST] isEqual:infoType]) {
    request = [[SDLAddCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_HOURLY_NOW)];
    [request setVrCommands:[NSMutableArray arrayWithObject:@"Now"]];
    [self sendRequest:request];
  } else {
    request = [[SDLAddCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_DAILY_TODAY)];
    [request setVrCommands:[NSMutableArray arrayWithObject:@"Today"]];
    [self sendRequest:request];
    
    request = [[SDLAddCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_DAILY_TOMORROW)];
    [request setVrCommands:[NSMutableArray arrayWithObject:@"Tomorrow"]];
    [self sendRequest:request];
  }
}
```

The method above will create the voice commands for forecasts. You may have noticed that this method has a parameter to specify what type of forecast is mentioned. Based on this parameter, the method will create voice only commands without any menu parameter. These voice commands will not show up in the in-app menu but are available to the user via voice. This way you can increase the usability of your app in specific use cases. The voice command `show list` is also surrounded and added only for forecast. This will be helpful for weather alerts as we want to have another voice command there instead, which we'll add later.

Again, don't forget to create a method to delete these commands.

```objc
- (void)deleteListVoiceCommands:(InfoType *)infoType {
  SDLDeleteCommand *request;
 
  if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
    request = [[SDLDeleteCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_SHOW_LIST)];
    [self sendRequest:request];
  }
  
  request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_LIST_BACK)];
  [self sendRequest:request];
  
  if ([infoType isEqual:[InfoType HOURLY_FORECAST]]) {
    request = [[SDLDeleteCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_HOURLY_NOW)];
    [self sendRequest:request];
  } else {
    request = [[SDLDeleteCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_DAILY_TODAY)];
    [self sendRequest:request];
        
    request = [[SDLDeleteCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_DAILY_TOMORROW)];
    [self sendRequest:request];
  }
}
```

These two voice commands will be added when a "forecast" command is executed and removed when the “back” command is executed. The "list" command will be used in a later step in this section to skip the list and go directly to a specific day or hour.

Now we need two new voice commands, to seek to the next and previous element of the list. These voice commands are more dynamic. The voice command “previous” must not be available while the first element is presented to the user. Same rule applies to “next” while the last element is presented to the user. Let’s add methods to add and delete these voice commands.

```objc
// file SmartDeviceLinkService.m

#define CMDID_LIST_NEXT      111
#define CMDID_LIST_PREVIOUS  112

- (void)sendListNextVoiceCommand {
  SDLMenuParams *menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Next"];
  [menuparams setPosition:@(1)]; 
  SDLAddCommand *request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_LIST_NEXT)]; 
  [request setVrCommands:[NSMutableArray arrayWithObject:@"Next"]]; 
  [self sendRequest:request];
}

- (void)deleteListNextVoiceCommand {
  SDLDeleteCommand *request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_LIST_NEXT)];
  [self sendRequest:request];
}
```

Nearly identical code applies to create the previous voice command.

```
- (void)sendListPreviousVoiceCommand {
  SDLMenuParams *menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Previous"];
  [menuparams setPosition:@(2)]; 
  SDLAddCommand *request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_LIST_PREVIOUS)]; 
  [request setVrCommands:[NSMutableArray arrayWithObject:@"Previous"]]; 
  [self sendRequest:request];
}

- (void)deleteListPreviousVoiceCommand {
  SDLDeleteCommand *request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_LIST_PREVIOUS)];
  [self sendRequest:request];
}
```

These four methods will be called, based on the current list index, to add or remove the voice commands to go to the next or previous element of the list. The following method is used to identify when to send or delete these voice commands.

```objc
- (BOOL)updateListVoiceCommandsWithNewIndex:(NSInteger)newIndex 
                                  ofNewList:(NSArray *)newList 
                               withOldIndex:(NSInteger)oldIndex 
                                  ofOldList:(NSArray *)oldList {
  BOOL newIsFirst, newIsLast, oldIsFirst, oldIsLast, modified;
  
  modified = NO;
  newIsFirst = (newIndex == 0);
  newIsLast = (newIndex + 1 == [newList count]);

  if (oldIndex == -1) {
    oldIsFirst = YES;
    oldIsLast = YES;
  } else {
    oldIsFirst = (oldIndex == 0);
    oldIsLast = (oldIndex + 1 == [oldList count]);
  }

  if (newIsFirst == NO && oldIsFirst == YES) {
    [self sendListPreviousVoiceCommand];
    modified = YES;
  } else if (newIsFirst == YES && oldIsFirst == NO) {
    [self deleteListPreviousVoiceCommand];
    modified = YES;
  }

  if (newIsLast == NO && oldIsLast == YES) {
    [self sendListNextVoiceCommand];
    modified = YES;
  } else if (newIsLast == YES && oldIsLast == NO) {
    [self deleteListNextVoiceCommand];
    modified = YES;
  }

  return modified;
}
```

This method is able to send or delete the voice commands to go to the next or previous element of a list. First it identifies if the new element of the new list is the first or last element of it. Then it does the same for the old element of the old list with a small addition. If the old index is set to the value “-1”, it determines that no element or list is on the screen. After this is done, it can compare if a voice command has to be added or removed.

The reason this method doesn't use the same array is that the old list will be replaced by a new list as soon as the backend provides updated weather data. There is a chance that the index of the currently shown element will be different in the updated list. This will help us in a later step when we cover how to update existing data.

To see the result of this step:

```
$ git checkout step-4.2
```

## Step 3: Show forecast element from list (Part 1)

We now have methods able to modify the list of available voice commands which are related to forecast. We can display a command to get forecasts on the screen, but these commands are not doing anything right now. This step will add two methods to submit the command to show forecasts and to show an actual forecast element.

The following method will be used to show an element of a forecast list. It can be an hourly forecast or a daily forecast, so we'll make it able to either. For now, we just need a method as a placeholder sending a dummy request to test if everything works. The fully functional method will be explained in a later step.

```objc
- (void)sendForecastAtIndex:(NSUInteger)index fromList:(NSArray *)forecasts infoType:(InfoType *)infoType withSpeak:(BOOL)withSpeak {  
  SDLShow *request = [[SDLShow alloc] init];

  if ([infoType isEqual:[InfoType DAILY_FORECAST]]) {
    [request setMainField1:@"Daily forecast"];
  } else {
    [request setMainField1:@"Hourly forecast"];
  }

  [request setMainField2:[NSString stringWithFormat:@"%i/%i", (int)index, (int)[forecasts count]]];
  [request setMainField3:@""];
  [request setMainField4:@""];
  [request setSoftButtons:[NSMutableArray array]];
  [self sendRequest:request];
}
```

This method accepts four parameters. The first is the index of the element in the list provided by the second parameter. The third parameter will specify if it is a daily or hourly forecast. This method creates a Show request and sets the first line to the type of information provided. The second line will show the index of your list. The last parameter is unused right now but will be used to send or not to send the `Speak` request. Furthermore, this method removes all soft buttons already present on the head unit. If you leave this out the head unit could keep the list of soft buttons sent by an older `Show` request.

Now we can start with the method to prepare the app for the forecast. This method will be called later by the voice commands to enter daily or hourly forecast.

```objc
// file SmartDeviceLinkService.m

- (void)sendForecastList:(NSArray *)forecasts infoType:(InfoType *)infoType withSpeak:(BOOL)withSpeak {
...
}
```

To start, we must validate that forecast elements are available. 

```objc
  if (forecasts && [forecasts count] > 0) {
```

Then to simplify the behavior, we need to limit the amount of days and hours. The reason for this is simple: enforcing only seven days for daily forecast and 24 hours for hourly forecasts will prevent a weekday or hour from coming up multiple times.

```objc
    if ([infoType isEqual:[InfoType DAILY_FORECAST]]) {
      forecasts = [forecasts subarrayWithRange:NSMakeRange(0, MIN([forecasts count], 7))];
    } else if ([infoType isEqual:[InfoType HOURLY_FORECAST]]) {
      forecasts = [forecasts subarrayWithRange:NSMakeRange(0, MIN([forecasts count], 24))];
    }
```

The following code is tricky. It determines if this method has beens called when forecasts are already presented to the user. This can happen when the backend provided updated weather data that we want to provide to the user. There is a chance that the index of the currently shown element does not match anymore. This can happen when the last update is more than one hour ago and hourly forecasts are shown on the screen. It tries to find out the new index by comparing the old forecast element with all new ones until the same forecast is found. If the welcome message is still on the screen, we need to remove the old voice commands and replace them with the voice commands needed for forecasts.

```objc
    NSUInteger index = 0;
    if ([infoType isEqual:[self currentInfoType]]) {
      Forecast *oldForecast = [[self currentInfoTypeList] 
                               objectAtIndex:[self currentInfoTypeListIndex]];

      for (NSUInteger newindex = 0; newindex < [forecasts count]; newindex++) {
        Forecast *newForecast = [forecasts objectAtIndex:index];
        
        if ([[newForecast date] isEqualToDate:[oldForecast date]]) {
          index = newindex;
          break;
        }
      }
    } else {
      [self deleteWeatherVoiceCommands];
      [self sendListVoiceCommands:infoType];
    }
```

The commands to seek to the next or previous element will be used in the next method called. At the end, we will assign the new data to the properties we defined earlier. 

```objc
    [self sendForecastAtIndex:index fromList:forecasts infoType:infoType withSpeak:withSpeak];

    [self setCurrentInfoType:infoType];
    [self setCurrentInfoTypeList:forecasts];
    [self setCurrentInfoTypeListIndex:index];
```

If the app does not have any forecast data, it should show a popup to inform the user.

```objc
  } else {
    SDLAlert *alertRequest = [[SDLAlert alloc] init];
    [alertRequest setAlertText1:@"Forecast"];
    [alertRequest setAlertText2:@"not available"];
    [alertRequest setTtsChunks:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Forecast not available"]];
    [self sendRequest:alertRequest];
  }
```

We're finished with the method to add the forecast features. The following method will be used to undo everything from above. We will call this method “closeListInfoType” as it applies to daily and hourly forecasts as well as to weather alerts.

```objc
// file SmartDeviceLinkService.m

- (void)closeListInfoType:(InfoType *)infoType {
  [self deleteListVoiceCommands:infoType];
  [self deleteListNextVoiceCommand];
  [self deleteListPreviousVoiceCommand];
  
  [self setCurrentInfoType:[InfoType NONE]];
  [self setCurrentInfoTypeList:nil];
  [self setCurrentInfoTypeListIndex:-1];

  [self sendWelcomeMessageWithSpeak:NO];
  [self sendWeatherVoiceCommands];
  [self sendDefaultGlobalProperties];
}
```

These two methods will now be used by the voice commands to show the forecast list and to close the list again and return to the welcome screen. The request we are sending will show the info type on the first line of the screen. In addition, it deletes the other lines by sending an empty string. As we are sending an empty array for the list of soft buttons, they will be removed from the screen, too. Otherwise, they would remain on the screen. 

To see the result of this step:

```
$ git checkout step-4.3
```

## Step 4: Manage voice commands for forecasts (Part 2)

All basic methods to work with forecasts are now added but the voice commands will not do anything yet. Now we'[ll add code to the `onCommand` notification to call all these methods properly.

First we need to have a look at the notification.

```objc
- (void)onCommmand:(SDLOnCommand *)notification {
...
}
```

Now add two more cases for when the voice commands for daily or hourly forecast are executed.

```objc
    case CMDID_SHOW_DAILY_FORECAST: {
      [self sendForecastList:[manager dailyForecast] infoType:[InfoType DAILY_FORECAST] withSpeak:YES];
      break;
    }
    case CMDID_SHOW_HOURLY_FORECAST: {
      [self sendForecastList:[manager hourlyForecast] infoType:[InfoType HOURLY_FORECAST] withSpeak:YES];
      break;
    }
```

These two cases are very simple. The method `sendForecastList` manages everything needed to delete and create voice commands. The next ones will be more interesting.

````objc
    case CMDID_LIST_NEXT: {
      InfoType *infoType = [self currentInfoType];
      if ([self currentInfoTypeListIndex] + 1 < [[self currentInfoTypeList] count]) {
        NSInteger index = [self currentInfoTypeListIndex] + 1;
        if ([infoType isEqual:[InfoType DAILY_FORECAST]] || [infoType isEqual:[InfoType HOURLY_FORECAST]]) {
          [self sendForecastAtIndex:index fromList:[self currentInfoTypeList] infoType:infoType withSpeak:YES];
        }        
        [self setCurrentInfoTypeListIndex:index];
      }
      break;
    }
    case CMDID_LIST_PREVIOUS: {
      InfoType *infoType = [self currentInfoType];
      if ([self currentInfoTypeListIndex] > 0) {
        NSInteger index = [self currentInfoTypeListIndex] - 1;
        if ([infoType isEqual:[InfoType DAILY_FORECAST]] || [infoType isEqual:[InfoType HOURLY_FORECAST]]) {
          [self sendForecastAtIndex:index fromList:[self currentInfoTypeList] infoType:infoType withSpeak:YES];
        }
        [self setCurrentInfoTypeListIndex:index];
      }
      break;
    }
````

These two cases will be used when the voice commands are exectued to seek to the next day or hour of a forecast by calling `sendForecastAtIndex`. Later in this tutorial we will extend these two cases to call a weather alert at a specific index. 

The following cases are only available when forecasts are shown and they should directly call a forecast element at a specific index. We can assume that `now` for hourly forecast will be always the first element. Same goes for `today` for daily forecast. The command `tomorrow` should always follow `today`, so that we show the second element of daily forecast.

```objc
    case CMDID_LIST_HOURLY_NOW: {
      [self sendForecastAtIndex:0 fromList:[self currentInfoTypeList] infoType:[self currentInfoType] withSpeak:YES];
      [self setCurrentInfoTypeListIndex:0];
      break;
    }
    case CMDID_LIST_DAILY_TODAY: {
      [self sendForecastAtIndex:0 fromList:[self currentInfoTypeList] infoType:[self currentInfoType] withSpeak:YES];
      [self setCurrentInfoTypeListIndex:0];
      break;
    }
    case CMDID_LIST_DAILY_TOMORROW: {
      [self sendForecastAtIndex:1 fromList:[self currentInfoTypeList] infoType:[self currentInfoType] withSpeak:YES];
      [self setCurrentInfoTypeListIndex:1];
      break;
    }
    case CMDID_LIST_BACK: {
      [self closeListInfoType:[self currentInfoType]];
      break;
    }
...
}
```

With this code, you should be able to see how the commands are being deleted and recreated based on the current context shown on the screen, either the welcome screen or the forecast.

Finally, we should manage the repeat method to cover forecast.

```objc
- (void)repeatWeatherInformation {
    WeatherDataManager *manager = [WeatherDataManager sharedManager];
    InfoType *infoType = [self currentInfoType];
    if ([[InfoType WEATHER_CONDITIONS] isEqual:infoType]) {
        [self sendWeatherConditions:[manager weatherConditions] withSpeak:YES];
    } else if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
        [self sendForecastAtIndex:[self currentInfoTypeListIndex]
                         fromList:[self currentInfoTypeList]
                         infoType:infoType
                        withSpeak:YES];
    }
}
```

To see the result of this step:

```
$ git checkout step-4.4
```

## Step 5: Manage soft buttons for forecasts

After we manage voice commands, we should manage soft buttons for the different states of the app.

First, we should add a few more soft buttons for the welcome screen and for the screen of current weather conditions. We will add soft buttons to show the daily and hourly forecast if space is available.

```objc
// file SmartDeviceLinkService.m

#define BTNID_SHOW_DAILY_FORECAST     202
#define BTNID_SHOW_HOURLY_FORECAST    203
...
- (NSMutableArray *)buildDefaultSoftButtons {
...
  if ([self softButtonsAvailable] > 1) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    [button setSoftButtonID:@(BTNID_SHOW_DAILY_FORECAST)]; 
    [button setText:@"Daily"];
    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button];
  }

  if ([self softButtonsAvailable] > 2) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    [button setSoftButtonID:@(BTNID_SHOW_HOURLY_FORECAST)]; 
    [button setText:@"Hourly"];
    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button];
  }
    
  return buttons; 
}
```

The method to build the array of soft buttons now contains buttons to access daily and hourly forecasts easily. The app should not use more soft buttons than allowed. For this reason, we check if there is space to add the soft button to the list.

Next, we need a method to build the list of soft buttons when forecasts are shown on the screen. This method will set soft buttons to move to the next or previous day, show the whole list of the forecast and to return to the welcome screen. 

```objc
// file SmartDeviceLinkService.m

#define BTNID_LIST_NEXT         211
#define BTNID_LIST_PREVIOUS     212
#define BTNID_LIST_INACTIVE     213
#define BTNID_LIST_SHOW_LIST    214
#define BTNID_LIST_BACK         215
...
- (NSMutableArray *)buildListSoftButtons:(InfoType *)infoType withPrevious:(BOOL)withPrevious withNext:(BOOL)withNext {
  NSMutableArray *buttons = nil;

  if ([self softButtonsAvailable] > 0) {
    buttons = [NSMutableArray arrayWithCapacity:4]; 

    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    if (withPrevious) {
      [button setSoftButtonID:@(BTNID_LIST_PREVIOUS)]; 
      [button setText:@"<"];
    } else {
      [button setSoftButtonID:@(BTNID_LIST_INACTIVE)]; 
      [button setText:@"-"];
    }

    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button]; 
  }

  if ([self softButtonsAvailable] > 1) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    if (withNext) {
      [button setSoftButtonID:@(BTNID_LIST_NEXT)]; 
      [button setText:@">"];
    } else {
      [button setSoftButtonID:@(BTNID_LIST_INACTIVE)]; 
      [button setText:@"-"];
    }

    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button]; 
  }

  if ([self softButtonsAvailable] > 2) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
      [button setSoftButtonID:@(BTNID_LIST_SHOW_LIST)]; 
      [button setText:@"List"]; 
    }
    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]];
    [buttons addObject:button]; 
  }    
        
  if ([self softButtonsAvailable] > 3) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    [button setSoftButtonID:@(BTNID_LIST_BACK)]; 
    [button setText:@"Back"];
    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button]; 
  }
      
  return buttons; 
}
```

This method will create the list of soft buttons when forecasts are shown on the screen. The two soft buttons to seek to the next or previous day or hour are set depending on the parameters. These soft buttons should be available only if it is applicable, based on the current element of the list. To solve this we add a soft button that does not react to user interaction. We can now use this method immediately by changing the forecast method.

```objc
// file SmartDeviceLinkService.m

- (void)sendForecastAtIndex:(NSUInteger)index fromList:(NSArray *)forecasts infoType:(InfoType *)InfoType withSpeak:(BOOL)withSpeak {
...
  [request setSoftButtons:[self buildListSoftButtons:infoType withPrevious:YES withNext:YES]];
  [self sendRequest:request];
}
```

You can test your app to see these soft buttons on the screen. These buttons don't react to user interaction, but the following code will fix this and link the methods we have with the notification.

```objc
// file SmartDeviceLinkService.m

- (void)onOnButtonPress:(SDLOnButtonPress *)notification {
...
      case BTNID_SHOW_DAILY_FORECAST: {
        [self sendForecastList:[manager dailyForecast] infoType:[InfoType DAILY_FORECAST] withSpeak:YES];
        break;
      }
      case BTNID_SHOW_HOURLY_FORECAST: {
        [self sendForecastList:[manager hourlyForecast] infoType:[InfoType HOURLY_FORECAST] withSpeak:YES];
        break;
      }
      case BTNID_LIST_NEXT: {
        InfoType *infoType = [self currentInfoType];
        if ([self currentInfoTypeListIndex] + 1 < [[self currentInfoTypeList] count]) {
          NSInteger index = [self currentInfoTypeListIndex] + 1;
          if ([infoType isEqual:[InfoType DAILY_FORECAST]] || [infoType isEqual:[InfoType HOURLY_FORECAST]]) {
            [self sendForecastAtIndex:index fromList:[self currentInfoTypeList] infoType:infoType withSpeak:YES];
          }
          [self setCurrentInfoTypeListIndex:index];
         }
        break;
      }
      case BTNID_LIST_PREVIOUS: {
        InfoType *infoType = [self currentInfoType];
        if ([self currentInfoTypeListIndex] > 0) {
          NSInteger index = [self currentInfoTypeListIndex] - 1;
          if ([infoType isEqual:[InfoType DAILY_FORECAST]] || [infoType isEqual:[InfoType HOURLY_FORECAST]]) {
            [self sendForecastAtIndex:index fromList:[self currentInfoTypeList] infoType:infoType withSpeak:YES];
          }
          [self setCurrentInfoTypeListIndex:index];
        }
        break;
      }
      case BTNID_LIST_BACK: {
        [self closeListInfoType:[self currentInfoType]];
        break;
      }
    }
  }
}
```

The soft buttons to show daily or hourly forecast and the button to turn back to the welcome screen will now work similar to voice commands.

To see the result of this step:

```
$ git checkout step-4.5
```

## Step 6: Manage global properties for forecasts

The app is now extended and has a lot more voice commands than before. It also modifies the available voice commands depending on the current state of the app. It is very important that we always provide the correct global properties in case the user needs help on how to use the app. Let’s update the existing methods and add a few more to send global properties based on the currently available voice commands.

```objc
// file SmartDeviceLinkService.m

- (void)sendDefaultGlobalProperties {
... 
    helpitem = [[SDLVRHelpItem alloc] init]; 
    [helpitem setPosition:@(2)]; 
    [helpitem setText:@"Daily forecast"];
    [helpitems addObject:helpitem]; 
    [prompts addObject:@"Daily forecast"];

    helpitem = [[SDLVRHelpItem alloc] init]; 
    [helpitem setPosition:@(3)]; 
    [helpitem setText:@"Hourly forecast"];
    [helpitems addObject:helpitem]; 
    [prompts addObject:@"Hourly forecast"];

    helpitem = [[SDLVRHelpItem alloc] init]; 
    [helpitem setPosition:@(4)]; 
    [helpitem setText:@"change units"];
    [helpitems addObject:helpitem]; 
    [prompts addObject:@"Change units"];
...
}
```

We are already done for the global properties in the default state. Now we need a new method that sets the global properties for forecast. 

```objc
- (void)sendListGlobalProperties:(InfoType *)infoType withPrevious:(BOOL)withPrevious withNext:(BOOL)withNext {
  SDLSetGlobalProperties *request = [[SDLSetGlobalProperties alloc] init];
  NSMutableArray *prompts = [NSMutableArray array];
  NSMutableArray *items = [NSMutableArray array];
  SDLVRHelpItem *helpitem;
  NSUInteger position = 1;

  if (withPrevious) {
    helpitem = [[SDLVRHelpItem alloc] init];
    [helpitem setPosition:@(position++)];
    [helpitem setText:@"Previous"];
    [items addObject:helpitem];
    [prompts addObject:@"Previous"];
  }

  if (withNext) {
    helpitem = [[SDLVRHelpItem alloc] init];
    [helpitem setPosition:@(position++)];
    [helpitem setText:@"Next"];
    [items addObject:helpitem]; 
    [prompts addObject:@"Next"];
  }

  helpitem = [[SDLVRHelpItem alloc] init];
  [helpitem setPosition:@(position++)];
  [helpitem setText:@"Back"];
  [items addObject:helpitem]; 
  [prompts addObject:@"Back"];

  if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
    helpitem = [[SDLVRHelpItem alloc] init];
    [helpitem setPosition:@(position++)];
    [helpitem setText:@"Show list"];
    [items addObject:helpitem]; 
    [prompts addObject:@"Show list"];
  }

  helpitem = [[SDLVRHelpItem alloc] init];
  [helpitem setPosition:@(position++)];
  [helpitem setText:@"Change units"];
  [items addObject:helpitem];
  [prompts addObject:@"Change units"];

  NSString *promptstring = [prompts componentsJoinedByString:@","];

  [request setHelpPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:promptstring]]; 
  [request setTimeoutPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:promptstring]]; 
  [request setVrHelpTitle:@"MobileWeather"];
  [request setVrHelp:items];
  [self sendRequest:request]; 
}
```

These global properties can be used now when showing the forecast on the screen. The method to send the default global properties is already called when the app returns to the welcome screen. We should call the new method as soon as a an element of a forecast is shown. This will be covered in the next step.

To see the result of this step:

```
$ git checkout step-4.6
```

## Step 7: Show forecast element from list of 2)

The previous steps have prepared the app to manage the creation and deletion of voice commands, soft buttons and so on. The next step will go deeper into the method to show the forecast list and its elements.

In a previous step we added a method to show the forecast list. This method is used to prepare the transition from the welcome screen to the forecast screen. We also added a method to show an element of a forecast to the screen. Currently this method is not fully functional because the previous steps were preparing the app to work with forecasts. Now we will get this method up and running.

First, remove everything inside the method so we can start from scratch.

```objc
// file SmartDeviceLinkService.m

- (void)sendForecastAtIndex:(NSUInteger)index fromList:(NSArray *)forecasts infoType:(InfoType *)InfoType withSpeak:(BOOL)withSpeak {
...
}
```

Now we can start to fill this method. First we will prepare a Show request that contains information from either for a daily or hourly forecast. This information includes:

* Week day and date time for daily forecast
* Hour for hourly forecast
* Condition title of the forecast
* Temperature
* Humidity
* Precipitation chance

First, we will start and create a variable to differ between daily and hourly forecast. Then, another variable will hold the actual element of the forecast. To receive date related information, we will add date formatters.

```objc
  BOOL isHourlyForecast = [infoType isEqual:[InfoType HOURLY_FORECAST]];
  Forecast *forecast = [forecasts objectAtIndex:index];

  NSDateFormatter *dateTimeFormatShow = [[NSDateFormatter alloc] init]; 
  [dateTimeFormatShow setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]]; 
  [dateTimeFormatShow setLocale:[[self localization] locale]]; 

  NSDateFormatter *weekDayFormatShow = [[NSDateFormatter alloc] init]; 
  [weekDayFormatShow setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]]; 
  [weekDayFormatShow setLocale:[[self localization] locale]]; 

  if (isHourlyForecast) {
    [dateTimeFormatShow setDateFormat:@"h a"];
    [weekDayFormatShow setDateFormat:@"E"];
  } else {
    [dateTimeFormatShow setDateFormat:@"MM/d"];
    [weekDayFormatShow setDateFormat:@"E"];
  }
```

Now we can prepare a few strings that hold the date related information and the condition title. In addition we will specify what unit types we need based on the configured unit type.

The condition title coming from the backend is very long. The original app will just use a shortened string for the title. The code snippet below will just use the whole string. You can see the code to use a shortened string in the repository.

```objc
  NSString *conditionTitleShow = [forecast conditionTitle]; 
  NSString *dateTimeStringShow = [dateTimeFormatShow stringFromDate:[forecast date]]; 
  NSString *weekDayStringShow = [weekDayFormatShow stringFromDate:[forecast date]]; 

  UnitPercentageType percentageType = UnitPercentageDefault; 
  UnitTemperatureType temperatureType = UnitTemperatureCelsius; 

  if ([[WeatherDataManager sharedManager] unit] == UnitTypeImperial) {
    temperatureType = UnitTemperatureFahrenheit; 
  }
```

The next piece of code is more tricky. We will call the method that updates the voice commands to seek to the next or previous element of a list. As mentioned, this method requries the new list and the new index to compare it with the old list and the old index. This way the app will work even if updates from the backend are coming in. When this method modifies the available voice commands it returns YES, which will force an update of the global properties.

Now we can start preparing the Show request. First, we will add the soft buttons and set all fields to a  empty string.

```objc
  if ([self updateListVoiceCommandsWithNewIndex:index 
                                      ofNewList:forecasts 
                                   withOldIndex:[self currentInfoTypeListIndex] 
                                      ofOldList:[self currentInfoTypeList]]) {
    [self sendListGlobalProperties:infoType
                      withPrevious:(index != 0) 
                          withNext:(index + 1 != [forecasts count])]; 
  }

  SDLShow *showRequest = [[SDLShow alloc] init]; 
  [showRequest setSoftButtons:
    [self buildListSoftButtons:infoType
                  withPrevious:(index != 0) 
                      withNext:(index + 1 != [forecasts count])]];
  [showRequest setMainField1:@""]; 
  [showRequest setMainField2:@""]; 
  [showRequest setMainField3:@""]; 
  [showRequest setMainField4:@""]; 
```

This is now the interesting part. Starting with hourly forecasts we want to show the hour of the forecast element followed by the condition title in the first line of text. The second line will be filled with the temperature, humidity and precipitation chance in the configured unit.

```objc
  if (isHourlyForecast) {
    [showRequest setMainField1:[NSString stringWithFormat:
      @"%1$@: %2$@", dateTimeStringShow, conditionTitleShow]]; 

    if ([self textFieldsAvailable] >= 2) {
      [showRequest setMainField2:[NSString stringWithFormat:@"%1$@, %2$@, %3$@",
        [[forecast temperature] stringValueForUnit:temperatureType shortened:YES], 
        [[forecast humidity] stringValueForUnit:percentageType shortened:YES], 
        [[forecast precipitationChance] stringValueForUnit:percentageType shortened:YES]]]; 
    }
  }
```

We will also cover the daily forecast. Similarly to the hourly forecast, we will show the week day followed by the condition title. The second line will be filled with the temperature range and its unit. We use slighty different methods compared to hourly forecasts because we only want the unit to come up once. In addition, in line two we will add humidity and precipitation chance just as we already did for hourly forecasts.

```objc
  else {
    [showRequest setMainField1:[NSString stringWithFormat:
      @"%1$@: %2$@", weekDayStringShow, conditionTitleShow]];

    if ([self textFieldsAvailable] >= 2) {
      [showRequest setMainField2:[NSString stringWithFormat:
        @"%1$.0f - %2$.0f %3$@, %4$@, %5$@",
        [[forecast lowTemperature] doubleValueForUnit:temperatureType],
        [[forecast highTemperature] doubleValueForUnit:temperatureType],
        [[forecast highTemperature] nameForUnit:temperatureType shortened:YES],
        [[forecast humidity] stringValueForUnit:percentageType shortened:YES],
        [[forecast precipitationChance] stringValueForUnit:percentageType shortened:YES]]];
    }
  }
```

And we are done. The Show request can now be sent to the head unit.

```objc
  [self sendRequest:showRequest];
```

Now we should move forward and prepare a Speak request. Similar to the method to show the current conditions, we need to use differend date formatters. We will use formats that sound more natural to the user, like the whole name of a week day or a month. 

```objc
  if (withSpeak) {
    NSDateFormatter *dateTimeFormatSpeak = [[NSDateFormatter alloc] init];
    [dateTimeFormatSpeak setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
    [dateTimeFormatSpeak setLocale:[[self localization] locale]];

    NSDateFormatter *weekDayFormatSpeak = [[NSDateFormatter alloc] init];
    [weekDayFormatSpeak setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
    [weekDayFormatSpeak setLocale:[[self localization] locale]];

    if (isHourlyForecast) {
      [dateTimeFormatSpeak setDateFormat:@"h a"];
      [weekDayFormatSpeak setDateFormat:@"EEEE"];
    } else {
      [dateTimeFormatSpeak setDateFormat:@"MMMM d"];
      [weekDayFormatSpeak setDateFormat:@"EEEE"];
    }
```

Now lets create the strings from the date of the forecast and specify a string that will contain the whole message to be spoken out by the head unit.

```objc
    NSString *dateTimeStringSpeak = [dateTimeFormatSpeak stringFromDate:[forecast date]];
    NSString *weekDayStringSpeak = [weekDayFormatSpeak stringFromDate:[forecast date]];
    NSString *speakString;
```

This string reference must now be set to an object. Lets format a string that contains all the information already provided through the Show request. As an example, the following string could be created: "At 1 PM it will be mostly cloudy, 24 degrees with 75 percent humidity, and a 0 percent precipitation chance."

The head unit can use this kind of string for the TTS engine to speak out this information naturally.

```objc
    if (isHourlyForecast) {
      speakString = [NSString stringWithFormat:@"At %1$@ it will be %2$@, %3$@ with %4$@ humidity, and a %5$@ precipitation chance.",
        dateTimeStringSpeak,
        [forecast conditionTitle],
        [[forecast temperature] stringValueForUnit:temperatureType shortened:NO],
        [[forecast humidity] stringValueForUnit:percentageType shortened:NO],
        [[forecast precipitationChance] stringValueForUnit:percentageType shortened:NO]];
    }
```

We're still missing the string for daily forecasts. This one could be: "Monday it will be mostly cloudy, 20 to 24 degrees with 75 percent humidity, and a 0 percent precipitation chance.". It is slightly different to hourly forecast and also to the content of the Show request. As you can see the whole name of the week day is used in this sentence and it sounds more natural.

```objc
    else {
      speakString = [NSString stringWithFormat:@"%1$@ it will be %2$@, %3$.0f to %4$.0f %5$@ with %6$@ humidity, and a %7$@ precipitation chance.",
         weekDayStringSpeak,
         [forecast conditionTitle],
         [[forecast lowTemperature] doubleValueForUnit:temperatureType],
         [[forecast highTemperature] doubleValueForUnit:temperatureType],
         [[forecast highTemperature] nameForUnit:temperatureType shortened:NO],
         [[forecast humidity] stringValueForUnit:percentageType shortened:NO],
         [[forecast precipitationChance] stringValueForUnit:percentageType shortened:NO]];
    }
```

The string to be spoken out is ready. Now we need to create the Speak request, set the TTS chunks and send it to the head unit.

```objc
    SDLSpeak *speakRequest = [[SDLSpeak alloc] init];
    [speakRequest setTtsChunks:[SDLTTSChunkFactory buildTTSChunksFromSimple:speakString]];
    [self sendRequest:speakRequest];
  }
```

Finished. Now you can present daily and hourly forecasts to the user.

To see the result of this step:

```
$ git checkout step-4.7
```

## Step 8: Select specific forecast element using interactions

Presenting a forecast now works very well. You can see daily and hourly forecasts and skip through days or hours. The voice commands are created and deleted and global properties are correctly set. However, the voice command to show the list of a forecast is non-functional. In this step we will create a choice set based on the current list of forecasts.

First we should add a method that creates an interaction choice set based on the forecast data. 

```objc
// file SmartDeviceLinkService.m

#define CHOICESET_LIST   400
...
@property NSArray *currentForecastChoices;
...
- (void)createForecastChoiceSetWithList:(NSArray *)forecasts ofType:(InfoType *)infoType {
...
}
```

For daily forecast we want to select a weekday. For hourly forecast we will show the date and the time but the voice will react to hour only. The commands "now", "today" and "tomorrow" should work, too. To do this we need date formatters.

```objc
    BOOL isHourlyForecast = [infoType isEqual:[InfoType HOURLY_FORECAST]];
    
    NSDateFormatter *dateFormatShow = [[NSDateFormatter alloc] init];
    [dateFormatShow setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
    [dateFormatShow setLocale:[[self localization] locale]];
    
    NSDateFormatter *dateFormatSpeak = [[NSDateFormatter alloc] init];
    [dateFormatSpeak setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
    [dateFormatSpeak setLocale:[[self localization] locale]];
    
    if (isHourlyForecast) {
        [dateFormatShow setDateFormat:@"MM/d h a"];
        [dateFormatSpeak setDateFormat:@"h a"];
    } else {
        [dateFormatShow setDateFormat:@"EEEE"];
        [dateFormatSpeak setDateFormat:@"EEEE"];
    }
```

The date formatters are done. Now we'll start creating the interaction choice set. Each element of the forecast will be one choice in this set, so we need to loop through the forecast list. The id of the choice set will be incremented so we can identify the element of the forecast when a choice is selected.

```objc
    SDLCreateInteractionChoiceSet *request = [[SDLCreateInteractionChoiceSet alloc] init];
    [request setChoiceSet:[NSMutableArray arrayWithCapacity:[forecasts count]]];
    [request setInteractionChoiceSetID:@(CHOICESET_LIST)];
    
    for (Forecast *forecast in forecasts) {
        SDLChoice *choice = [[SDLChoice alloc] init];
        [choice setChoiceID:@(CHOICESET_LIST + [[request choiceSet] count] + 1)];
        [choice setMenuName:[dateFormatShow stringFromDate:[forecast date]]];
        
        [choice setVrCommands:[NSMutableArray array]];
        [[choice vrCommands] addObject:[dateFormatSpeak stringFromDate:[forecast date]]];
```

The loop is not closed right now. To make sure that the vr commands "now", "today" and "tomorrow" are available they should be added to the choices. Then we can add those choices to the set.

```objc
        if (isHourlyForecast) {
            if ([[request choiceSet] count] == 0) {
                [[choice vrCommands] addObject:@"Now"];
            }
        } else {
            if ([[request choiceSet] count] == 0) {
                [[choice vrCommands] addObject:@"Today"];
            } else if ([[request choiceSet] count] == 1) {
                [[choice vrCommands] addObject:@"Tomorrow"];
            }
        }
        
        [[request choiceSet] addObject:choice];
    }
```

The choice set is done, and we are almost ready to send it to the head unit. To identify the element of the forecast we need to know the list of available choices. The easiest way to do this is to remember the choices in a property. Then we can send the request and finish the method.

```objc
    [self setCurrentForecastChoices:[request choiceSet]];
    [self sendRequest:request];
}
```

The method can now create the choice set of the forecast. We just need to create a method to delete this choice set again.

```objc
- (void)deleteForecastChoiceSet {
  SDLDeleteInteractionChoiceSet *request = [[SDLDeleteInteractionChoiceSet alloc] init];
  [request setInteractionChoiceSetID:@(CHOICESET_LIST)];  
  [self setCurrentForecastChoices:nil];
  [self sendRequest:request];
}
```

This very simple method sends a request to delete the choice set and removes the choices from the property.

Choice set management is done but we don't have any method to perform it. The following method performs an interaction for either daily or hourly forecasts.

```objc
- (void)performForecastInteractionWithMode:(SDLInteractionMode *)mode {
  SDLPerformInteraction *request = [[SDLPerformInteraction alloc] init];
    
  if ([[self currentInfoType] isEqual:[InfoType DAILY_FORECAST]]) {
    [request setInitialText:@"Select day"];
    [request setInitialPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Please select a day of the forecast."]];
    [request setHelpPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"a day of week, like monday, tuesday, or today, tomorrow"]];
    [request setTimeoutPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"a day of week, today, tomorrow"]];
  } else if ([[self currentInfoType] isEqual:[InfoType HOURLY_FORECAST]]) {
    [request setInitialText:@"Select hour"];
    [request setInitialPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Please select an hour of the forecast."]];
    [request setHelpPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"an hour, like 11 am, or now"]];
    [request setTimeoutPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"an hour, now"]];
  }
    
  [request setInteractionChoiceSetIDList:[NSMutableArray arrayWithObject:@(CHOICESET_LIST)]];
  [request setInteractionMode:(mode ? mode : [SDLInteractionMode BOTH])];
  [request setTimeout:@(60000)];
  [self sendRequest:request];
}
```

The method creates the request and sets every help related property either for daily or hourly forecast. The rest required for this request is very easy and already explained in the section on changing units.

The response of the interaction performed must be handled properly. Lets extend the repsonse method for PerformInteraction requests.

```objc
- (void)onPerformInteractionResponse:(SDLPerformInteractionResponse *)response {
...
  else if ([self currentForecastChoices]) {
    for (SDLChoice *choice in [self currentForecastChoices]) {
      NSUInteger listChoiceID = [[choice choiceID] unsignedIntegerValue];
      if (listChoiceID == choiceID) {
        NSUInteger index = listChoiceID - CHOICESET_LIST - 1;                    
        [self sendForecastAtIndex:index fromList:[self currentInfoTypeList] infoType:[self currentInfoType] withSpeak:YES];
        [self setCurrentInfoTypeListIndex:index];
        break;
      }
    }
  }
}
```

As you can see, we are using the choices to identify the forecast element selected. Then we will call the method to show the forecast element at the specific index. That's all we need to do.

Creation, deletion and performing the interaction choice set for forecasts is now possible. The last thing to do is to create and delete it at the right position and to link the voice commands and soft buttons to use these methods. Lets start with creating and deleting the choice set.

```objc
- (void)sendForecastList:(NSArray *)forecasts infoType:(InfoType *)infoType withSpeak:(BOOL)withSpeak {
...
  if ([infoType isEqual:[self currentInfoType]]) {
    [self deleteForecastChoiceSet];
...
  } else {
...
  }
  
  [self createForecastChoiceSetWithList:forecasts ofType:infoType];
...
}
...
- (void)closeListInfoType:(InfoType *)infoType {
  if ([[InfoType HOURLY_FORECAST] isEqual:infoType] || [[InfoType DAILY_FORECAST] isEqual:infoType]) {
    [self deleteForecastChoiceSet];
  }
...
}
```

When we want to show forecasts on the screen we need to create the choice set. As already mentioned in this section, it is possible for the backend to update the data of the forecast. In this case we must delete the old data and recreate the choice set using the new data. We also need to delete the choice set when the forecast view is closed, when the voice command "back" is performed.

Now we can link the voice commands and soft buttons to perform this interaction.

```objc
- (void)onCommand:(SDLOnCommand *)notification {
...
    case CMDID_LIST_SHOW_LIST: {
      SDLInteractionMode * mode = nil;        
      if ([[SDLTriggerSource MENU] isEqual:[notification triggerSource]]) {
        mode = [SDLInteractionMode MANUAL_ONLY];
      } else {
        mode = [SDLInteractionMode BOTH];
      }
      [self performForecastInteractionWithMode:mode];
      break;
    }
...
}
...
- (void)onButtonPress:(SDLOnButtonPress *)notification {
...
    case BTNID_LIST_SHOW_LIST: {
      [self performForecastInteractionWithMode:[SDLInteractionMode MANUAL_ONLY]];
       break;
    }
...
}
```

The voice command and the button will now perform this interaction. You can select a day or an hour of a forecast directly without the need to seek through the whole list. This use case is very interesting when elements of a list can be identified with an easy voice command.

To see the result of this step:

```
$ git checkout step-4.8
```

## Step 9: Automatically update weather data

The app can handle and work with weather data just received from the server. Currently the app only uses this ability to determine if there is an unknown weather alert, but we could do more. This step will allow the app to automatically update the screen when new weather conditions arrive.

To enable this feature, we add a few lines of code to the method `handleWeatherDataUdpate:`.

```objc
- (void)handleWeatherDataUpdate:(NSNotification *)notification {
  ...
  InfoType *infoType = [self currentInfoType];
  if ([[InfoType WEATHER_CONDITIONS] isEqual:infoType]) {
    WeatherConditions *conditions = [[notification userInfo] objectForKey:@"weatherConditions"];
    [self sendWeatherConditions:conditions withSpeak:NO];
  } else if ([[InfoType DAILY_FORECAST] isEqual:infoType]) {
    NSArray *forecast = [[notification userInfo] objectForKey:@"dailyForecast"];
    [self sendForecastList:forecast infoType:infoType withSpeak:NO];
  } else if ([[InfoType HOURLY_FORECAST] isEqual:infoType]) {
    NSArray *forecast = [[notification userInfo] objectForKey:@"hourlyForecast"];
    [self sendForecastList:forecast infoType:infoType withSpeak:NO];
  }
}
```

With the information type we can add here the automatic update for forecast as well as for current weather conditions. Very interesting is the call of the methods with no speak. The automatic update works with no voice, so only the head unit screen will be updated. This way the user will not be distracted by an unexpected `Speak` request. 

To see the result of this step:

```
$ git checkout step-4.9
```
