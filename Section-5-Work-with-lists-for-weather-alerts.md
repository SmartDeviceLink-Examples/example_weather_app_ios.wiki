# Section 5: Work with lists for weather alerts

Right now the app is capable of handling lists of daily and hourly forecast. Currently the user has only one chance to recognize a weather alert by looking at the push notification. We should provide a list of all weather alerts to the user to enable the review of them. This section of the tutorial will make use of what we learned from the section before and list all weather alerts to the user. 

If you want to have a look at the result of this section, please feel free to check out the changes to the project. Still you may not come around going through step 1 of section 1 to create the SmartDeviceLink SDK.

```
$ git checkout section-5
```

## Step 1: Manage voice commands for weather alerts (Part 1)

First we will start manage voice commands related to weather alerts. At the beginning we will add a voice command called `show alerts` to access weather alerts.

```objc
#define CMDID_SHOW_ALERTS             104
...
- (void)sendWeatherVoiceCommands {
  ... 
  menuparams = [[SDLMenuParams alloc] init];
  [menuparams setMenuName:@"Alerts"];
  [menuparams setPosition:@(4)];
  request = [[SDLAddCommand alloc] init];
  [request setMenuParams:menuparams];
  [request setCmdID:@(CMDID_SHOW_ALERTS)];
  [request setVrCommands:[NSMutableArray arrayWithObjects:
     @"alerts", @"show alerts", nil]];
  [self sendRequest:request];
}

- (void)deleteWeatherVoiceCommands {
  ...
  request = [[SDLDeleteCommand alloc] init];
  [request setCmdID:@(CMDID_SHOW_ALERTS)];
  [self sendRequest:request];
}
```

This voice command will be used to start showing the list of weather alerts. It will work the same way as the commands to show daily and hourly forecasts.

Now we need to modify the method to add and remove voice commands for lists. For weather alerts we want the command `show message` instead of `show list` to show the detailed message of the current weather alert. Below you can see the two methods to add or delete list related voice commands. Right after the code to add the `show list` voice command we will add our `else if` when weather alerts will be shown.

```objc
#define CMDID_LIST_SHOW_MESSAGE      118
...
- (void)sendListVoiceCommands:(InfoType *)infoType {
  ...
  } else if ([[InfoType ALERTS] isEqual:infoType]) {
    menuparams = [[SDLMenuParams alloc] init];
    [menuparams setMenuName:@"Show message"];
    [menuparams setPosition:@(3)];
    request = [[SDLAddCommand alloc] init];
    [request setMenuParams:menuparams];
    [request setCmdID:@(CMDID_LIST_SHOW_MESSAGE)];
    [request setVrCommands:[NSMutableArray arrayWithObjects:
       @"message", @"show message", nil]];
    [self sendRequest:request];
  }
  ...
}

- (void)deleteListVoiceCommands:(InfoType *)infoType {
  ...
  } else if ([[InfoType ALERTS] isEqual:infoType]) {
    request = [[SDLDeleteCommand alloc] init];
    [request setCmdID:@(CMDID_LIST_SHOW_MESSAGE)];
    [self sendRequest:request];
  }
  ...
}
```

You can already see that we are reusing a lot of code for forecasts. All the methods for the voice commands to seek to the next or previous element can be used without any modification. There is no need to code them again.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.1
```

## Step 2: Show weather alert element from list (Part 1)

Voice commands are now handled for weather alerts. We should now add a dummy method to show a weather alert at a specific index. Same as we did already for forecasts. Later in this section we will add the feature to show the detailed message of a weather alert. Let's add a placeholder so we can link voice commands and soft buttons to this method.

```objc
- (void)sendAlertAtIndex:(NSUInteger)index fromList:(NSArray *)alerts withSpeak:(BOOL)withSpeak {
    SDLShow *request = [[SDLShow alloc] init];
    [request setMainField1:@"Weather alert"];
    [request setMainField2:[NSString stringWithFormat:@"%i/%i", (int)index, (int)[alerts count]]];
    [request setMainField3:@""];
    [request setMainField4:@""];
    [request setSoftButtons:[NSMutableArray array]];
    [self sendRequest:request];
}

- (void)sendAlertMessageAtIndex:(NSUInteger)index {
}
```

This method should be fine for the beginning to finish up the management of the voice commands. Next we will add the actual method to start showing weather alerts. There is no need to go through this method step by step because it looks almost the same as the method for forecasts.

```objc
- (void)sendAlertList:(NSArray *)alerts withSpeak:(BOOL)withSpeak {
  if (alerts && [alerts count] > 0) {
    NSUInteger index = 0;
        
    if ([[InfoType ALERTS] isEqual:[self currentInfoType]]) {
      Alert *oldAlert = [[self currentInfoTypeList] objectAtIndex:[self currentInfoTypeListIndex]];
            
      for (NSUInteger newindex = 0; newindex < [alerts count]; newindex++) {
        Alert *newAlert = [alerts objectAtIndex:index];
                
        if ([newAlert isEqualToAlert:oldAlert]) {
          index = newindex;
          break;
        }
      }
    } else {
      [self deleteWeatherVoiceCommands];
      [self sendListVoiceCommands:[InfoType ALERTS]];
    }
        
    [self sendAlertAtIndex:index fromList:alerts withSpeak:withSpeak];
        
    [self setCurrentInfoType:[InfoType ALERTS]];
    [self setCurrentInfoTypeList:alerts];
    [self setCurrentInfoTypeListIndex:index];
  } else {
    SDLAlert *alertRequest = [[SDLAlert alloc] init];
    [alertRequest setAlertText1:@"No"];
    [alertRequest setAlertText2:@"Alerts"];
    [alertRequest setTtsChunks:
       [SDLTTSChunkFactory buildTTSChunksFromSimple:@"No weather alerts at this time."]];
    [self sendRequest:alertRequest];
  }
}
```

Same as for forecasts this method will check if weather alerts are already shown on the screen to identify the new index of the currently shown weather alert. Then it calls the method to show the weather alert at the index. Weather alerts are very rare. Therefore the last few lines of code may be called very often. We should inform the user that there is no weather alert at this time.

This is it for now. There is no need to modify the method to close the list. Later we will extend these method to show the actual weather alert at the second part.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.2
```

## Step 3: Manage voice commands for weather alerts (Part 2)

Weather alerts are now prepared. We need to change a few things in our app to get the correct methods being called. To reuse the voice commands to seek to the next or previous element to the list we need to change the behavior by a little bit.

First we need to have a look at the notification.

```objc
- (void)onCommmand:(SDLOnCommand *)notification {
...
}
```

First we can add a simple case to this method to start showing weather alerts on the screen. In addition let's just link the `show message` voice command.

```objc
    case CMDID_SHOW_ALERTS: {
      [self sendAlertList:[manager alerts] withSpeak:YES];
      break;
    }
    case CMDID_LIST_SHOW_MESSAGE: {
      [self sendAlertMessageAtIndex:[self currentInfoTypeListIndex]];
      break;
    }
```

This was easy. Now we just need to add the lines to seek to the next weather alert when `next` or `previous` are performed. We will add our `else if` below the questions if we are looking at forecasts.

```objc
    case CMDID_LIST_NEXT: {
        ...
        } else if ([infoType isEqual:[InfoType ALERTS]]) {
          [self sendAlertAtIndex:index fromList:[self currentInfoTypeList] withSpeak:YES];
        }
        [self setCurrentInfoTypeListIndex:index];
      }
      break;
    }
    case CMDID_LIST_PREVIOUS: {
        ...
        } else if ([infoType isEqual:[InfoType ALERTS]]) {
          [self sendAlertAtIndex:index fromList:[self currentInfoTypeList] withSpeak:YES];
        }
        [self setCurrentInfoTypeListIndex:index];
      }
      break;
    }
```

With this code, you should be ready to see how the commands are being deleted and recreated based on the current context shown on the screen, either the welcome screen, forecast or weather alerts.

At the end, we should manage the repeat method to cover weather alerts, too.

```objc
- (void)repeatWeatherInformation {
  ...
  } else if ([[InfoType ALERTS] isEqual:infoType]) {
    [self sendAlertAtIndex:[self currentInfoTypeListIndex]
                  fromList:[self currentInfoTypeList]
                 withSpeak:YES];
  }
}
```

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.3
```

## Step 4: Manage soft buttons for weather alerts

Basic methods are now added to handle weather alerts. This step will modify the methods needed to create soft buttons related to weather alerts shown on the screen of the head unit.

First, we should add a soft button to access weather alerts from the welcome screen.

```objc
// file SmartDeviceLinkService.m

#define BTNID_SHOW_ALERTS     204
...
- (NSMutableArray *)buildDefaultSoftButtons {
...
  if ([self softButtonsAvailable] > 3) {
    SDLSoftButton *button = [[SDLSoftButton alloc] init]; 
    [button setSoftButtonID:@(BTNID_SHOW_ALERTS)]; 
    [button setText:@"Alerts"];
    [button setType:[SDLSoftButtonType TEXT]]; 
    [button setSystemAction:[SDLSystemAction DEFAULT_ACTION]]; 
    [buttons addObject:button];
  }
    
  return buttons; 
}
```

Very easy. Next we will create soft buttons while having alerts on the screen. We will reuse the method for forecasts but we don't want to add another interaction choice set. Instead we want to add a feature to show the detailed message of the weather alerts. Therefore we will add an `else if` to the method called `buildListSoftButton:...`.

```objc
// file SmartDeviceLinkService.m

#define BTNID_LIST_SHOW_MESSAGE 216
...
- (NSMutableArray *)buildListSoftButtons:(InfoType *)infoType withPrevious:(BOOL)withPrevious withNext:(BOOL)withNext {
  ...
    if ([[InfoType DAILY_FORECAST] isEqual:infoType] || [[InfoType HOURLY_FORECAST] isEqual:infoType]) {
      [button setSoftButtonID:@(BTNID_LIST_SHOW_LIST)]; 
      [button setText:@"List"]; 
    } else if ([[InfoType ALERTS] isEqual:infoType]) {
      [button setSoftButtonID:@(BTNID_LIST_SHOW_MESSAGE)]; 
      [button setText:@"Message"];
    }
  ...
}
```

With this code we now can add soft buttons to weather alerts.

```objc
- (void)sendAlertAtIndex:(NSUInteger)index fromList:(NSArray *)alerts withSpeak:(BOOL)withSpeak {
  ...
  [request setSoftButtons:[self buildListSoftButtons:[InfoType ALERTS] withPrevious:YES withNext:YES]];
  [self sendRequest:request];
}
```

Last thing missing is to link the two new soft buttons with the right methods to be called. 

```objc
- (void)onButtonPress:(SDLOnButtonPress *)notification {
  ...
      case BTNID_SHOW_ALERTS: {
        [self sendAlertList:[manager alerts] withSpeak:YES];
        break;
      }
      case BTNID_LIST_SHOW_MESSAGE: {
        [self sendAlertMessageAtIndex:[self currentInfoTypeListIndex]];
        break;
      }
  ...
}
```

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.4
```

## Step 5: Manage global properties for weather alerts

This step will not be that long. The global properties for weather alerts will be mostly the same as for forecasts. Therefore we will reuse most of the code and just add a few more lines of code to the existing methods.

Right after the part where `show list` is only added for forecast we will add `show message` for weather alerts.

```objc
- (void)sendListGlobalProperties:(InfoType *)infoType withPrevious:(BOOL)withPrevious withNext:(BOOL)withNext {
  ...
  } else if ([[InfoType ALERTS] isEqual:infoType]) {
    helpitem = [[SDLVRHelpItem alloc] init];
    [helpitem setPosition:@(position++)];
    [helpitem setText:@"Show message"];
    [items addObject:helpitem]; 
    [prompts addObject:@"Show message"];
  }
  ...
}
```

That's all we need to do. Only this one method will be different to forecasts.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.5
```

## Step 6: Show weather alert from list (Part 2)

It is time to add the real code to show the weather alert. In this step we will add similar code as for forecasts. The single method we will modify is the `sendAlertAtIndex:...`.

First, remove everything inside the method so we can start from scratch.

```objc
- (void)sendAlertAtIndex:(NSUInteger)index fromList:(NSArray *)alerts withSpeak:(BOOL)withSpeak {
...
}
```

Now we can start to fill this method. First we will prepare a `Show` request that contains information about  a specific weather alert. This information includes:

* Alert description
* Expiration date

First we will start and get the alert object. As we want to show it on the screen let's make sure that the user will know this alert. it does not need to be resent through push notifications. This can happen at the very beginning of the app when the app has not updated the weather data.

```objc
    Alert *alert = [alerts objectAtIndex:index];
    [[self currentKnownAlerts] addObject:alert];
```

Easy. As you have already seen a lot of times we need a date formatter to format the expiration date.
    
```objc
    NSDateFormatter *dateTimeFormatShow = [[NSDateFormatter alloc] init];
    [dateTimeFormatShow setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
    [dateTimeFormatShow setLocale:[[self localization] locale]];
    [dateTimeFormatShow setDateFormat:@"MM/d h a"];
    
    NSString *dateTimeStringShow = [dateTimeFormatShow stringFromDate:[alert dateExpires]];
```

The expiration date will be formatted using month, day and hour. It is rare but possible that weather alerts will last days. Therefore we need to ensure that this information is presented to the user.

The following code is almost copied from the method for forecasts. It will update the voice commands to seek to the next or previous alert and updates the global properties.

```objc
    if ([self updateListVoiceCommandsWithNewIndex:index
                                        ofNewList:alerts
                                     withOldIndex:[self currentInfoTypeListIndex]
                                        ofOldList:[self currentInfoTypeList]]) {
        [self sendListGlobalProperties:[InfoType ALERTS]
                          withPrevious:(index != 0)
                              withNext:(index + 1 != [alerts count])];
    }
```

Finally we can create the `Show` request. The request will get a list of soft buttons and, depending of the head unit, fill the lines of text.

```objc
    SDLShow *showRequest = [[SDLShow alloc] init];
    [showRequest setSoftButtons:
     [self buildListSoftButtons:[InfoType ALERTS] withPrevious:(index != 0) withNext:(index + 1 != [alerts count])]];
    
    if ([self textFieldsAvailable] == 1) {
        [showRequest setMainField1:[alert alertTitle]];
        [showRequest setMainField2:@""];
    }
    else {
        [showRequest setMainField1:dateTimeStringShow];
        [showRequest setMainField2:[alert alertTitle]];
    }
    
    [showRequest setMainField3:@""];
    [showRequest setMainField4:@""];
    
    [self sendRequest:showRequest];
```

This is it. Just send the request. Still we need to create the `Speak` request. This one will get another type of date formatter for the expiration date. As an example the `Speak` would be "Snowstorm until 5th of November, 11 AM" whereby the date is coming from the formatter. 

```objc
    if (withSpeak) {
        NSDateFormatter *dateTimeFormatSpeak = [[NSDateFormatter alloc] init];
        [dateTimeFormatSpeak setTimeZone:[NSTimeZone timeZoneForSecondsFromGMT:0]];
        [dateTimeFormatSpeak setLocale:[[self localization] locale]];
        [dateTimeFormatSpeak setDateFormat:@"d'. of' MMMM, h a"];
        
        NSString *dateTimeStringSpeak = [dateTimeFormatSpeak stringFromDate:[alert dateExpires]];
        
        SDLSpeak *speakRequest = [[SDLSpeak alloc] init];
        NSString *speakString = [NSString stringWithFormat:@"%@ until %@", [alert alertTitle], dateTimeStringSpeak];
        
        [speakRequest setTtsChunks:[SDLTTSChunkFactory buildTTSChunksFromSimple:speakString]];
        [self sendRequest:speakRequest];
    }
```

And we are done. This is the code we need to show weather alerts.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.6
```

## Step 7: Show weather alert scrollable message

Messages of weather alerts provides detailed information in text form about the situation. This step will use the `show message` voice command and soft button and present this message using the `ScrollableMessage` request. This request can be used when many lines of text must be presented to the user.

Based on the driver distraction rules of the country you are located `ScrollableMessage` may be available only when the vehicle is not in motion. The vehicle will inform the user that he has to stop the vehicle in order to see the `ScrollableMessage`. If you want you can detect if driver distraction rules are set to on by listening to the notification called `OnDriverDistraction:`.

The following code is small but show what is needed to use this request.

```objc
- (void)sendAlertMessageAtIndex:(NSUInteger)index {
  Alert *alert = [[self currentInfoTypeList] objectAtIndex:index];
        
  NSString *description = [alert alertDescription];
  
  if ([description length] > 500) {
     description = [[description substringToIndex:497] stringByAppendingString:@"..."];
  }
        
  SDLScrollableMessage *message = [[SDLScrollableMessage alloc] init];
  [message setScrollableMessageBody:description];
  [message setTimeout:@(60000)];
        
  [self sendRequest:message];
}
```

From now on. The user can read detailed information about a weather alert.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.7
```

## Step 8: Automatically update weather data

This step will extend the method called `handleWeatherDataUdpate:` with automatically updating the list of weather alerts. This is already done in the previous section when adding this feature for forecasts.

There are only a few lines of code need to be added for this right at the end of the method.

```objc
- (void)handleWeatherDataUpdate:(NSNotification *)notification {
  ...
  } else if ([[InfoType ALERTS] isEqual:infoType]) {
    NSArray *alerts = [[notification userInfo] objectForKey:@"alerts"];
    [self sendAlertList:alerts withSpeak:NO];
  }
}
```

Now the app can show weather alerts from a list, show the detailed information about the alert and automatically udpate. Mostly we reused for forecasts to handle weather alerts, too.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-5.8
```
