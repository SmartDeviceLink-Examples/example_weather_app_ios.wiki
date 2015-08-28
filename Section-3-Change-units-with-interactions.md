# Section 3: Change units with interactions

SmartDeviceLink supports voice prompts and voice interactions with the user. These interactions should be used when your app needs the user to make a decision to something. The MobileWeather app is capable to change the units in the app settings. We will use an interaction choice set to change the unit in SmartDeviceLink.

Interaction choice sets are a set of choices that an app can send to the head unit. After they are created an app can perform these choice sets multiple times. For this reason choice sets need a unique ID. Each choice of a set also needs a unique ID that will be sent to the app when the user made a choice.

The choice set we want to create to change the units can be created right after the app was started on the head unit. To perform this interaction we will add a voice command called "change units". This command will call a method to perform this interaction to change the unit. 

If you want to have a look at the result of this section, please feel free to check out the changes to the project. Still you may not come around going through step 1 of section 1 to create the SmartDeviceLink SDK.

```
$ git checkout section-3
```

## Step 1: Create interaction choice set

First we need to create an interaction choice set to select a unit type. We can select metric or imperial. These two choices will be the elements of your choice set. As already mentioned we need unique Ids for the choices and the choice set. Similar to voice commands we will define integer numbers for this. We also need to write a method that creates this choice set.

```objc
// file SmartDeviceLinkService.m

#define CHOICESET_CHANGE_UNITS          300
#define CHOICE_UNIT_METRIC              301
#define CHOICE_UNIT_IMPERIAL            302
...
- (void)createChangeUnitsInteractionChoiceSet {
  SDLCreateInteractionChoiceSet *request = [[SDLCreateInteractionChoiceSet alloc] init];
  NSMutableArray *choiceset = [NSMutableArray arrayWithCapacity:2];
  SDLChoice *choice; 

  choice = [[SDLChoice alloc] init]; 
  [choice setChoiceID:@(CHOICE_UNIT_METRIC)]; 
  [choice setMenuName:@"Metric"];
  [choice setVrCommands:[NSMutableArray arrayWithObjects:@"Metric", nil]];
  [choiceset addObject:choice];

  choice = [[SDLChoice alloc] init];
  [choice setChoiceID:@(CHOICE_UNIT_IMPERIAL)];
  [choice setMenuName:@"Imperial"];
  [choice setVrCommands:[NSMutableArray arrayWithObjects:@"Imperial", nil]];
  [choiceset addObject:choice];

  [request setChoiceSet:choiceset];
  [request setInteractionChoiceSetID:@(CHOICESET_CHANGE_UNITS)];

  [self sendRequest:request];
}
```

The most important parameter of this request is the choice set array. The Choice class provides the significant data for the head unit. Each choice will get a unique id and will be set to the name of the unit type. The parameter to set VR commands is an array that can hold multiple voice commands. This makes things easier if multiple, voice related options apply to one choice. This can happen if you want the user to pick a week day but you want "today" to be available, too. In this case you would have an array containing e.g. "Monday" and "Today" for the choice for Monday.

Now we need to call this method when the app gets started.

```objc
// file SmartDeviceLinkService.m

- (void)onOnHMIStatus:(SDLOnHMIStatus*)notification {
...
      [self sendWelcomeMessage];
      [self sendWeatherVoiceCommands];
      [self subscribeRepeatButton];
      [self createChangeUnitsInteractionChoiceSet];
...
}
```

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-3.1
```

## Step 2: Perform interaction request

In the previous step, we have added a method to create an interaction choice set. We now need a method to perform this interaction choice set.

```objc
// file SmartDeviceLinkService.m

- (void)performChangeUnitsInteractionWithMode:(SDLInteractionMode *)mode {
  SDLPerformInteraction *request = [[SDLPerformInteraction alloc] init];
  [request setInitialText:@"Change units"];
  [request setInitialPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"Please select a unit in metric or imperial"]];
  [request setHelpPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"metric, imperial"]];
  [request setTimeoutPrompt:[SDLTTSChunkFactory buildTTSChunksFromSimple:@"metric, imperial"]];
  [request setInteractionChoiceSetIDList:[NSMutableArray arrayWithObject:@(CHOICESET_CHANGE_UNITS)]];
  [request setInteractionMode:(mode ? mode : [SDLInteractionMode BOTH])];
  [request setTimeout:@(60000)];

  [self sendRequest:request];
}
```

This method will send a request to perform the interaction. Interactions can be performed in different modes. The interaction modes are:

* **VR_ONLY** to perform an interaction only in voice mode. The user will be able to select a choice by speaking out the choice.
* **MANUAL_ONLY** to perform an interaction only in manual mode. The user will be able to scroll 
* **BOTH** to perform an interaction first in voice mode and if this fails in manual mode. 

The interaction mode can be set using the parameter. The voice command that we will add now to perform this interaction can be called through voice or through the in-app menu. We will find out how the user performs this command and decide how to perform the interaction. But first we need to build the voice command.

```objc
// file SmartDeviceLinkService.m

#define CMDID_CHANGE_UNITS              105
...
- (void)sendChangeUnitsVoiceCommand {
  SDLAddCommand *request = nil;
  SDLMenuParams *menuparams = nil; 

  menuparams = [[SDLMenuParams alloc] init]; 
  [menuparams setMenuName:@"Change units"];
  [menuparams setPosition:@(5)]; 
  request = [[SDLAddCommand alloc] init]; 
  [request setMenuParams:menuparams]; 
  [request setCmdID:@(CMDID_CHANGE_UNITS)]; 
  [request setVrCommands:[NSMutableArray arrayWithObjects:
     @"Units", @"Change units", nil]]; 
  [self sendRequest:request]; 
}
```

This is very similar to the voice command to show the current conditions. Add this command right after the command to show the current conditions.

```objc
// file SmartDeviceLinkService.m

- (void)onOnHMIStatus:(SDLOnHMIStatus*)notification {
...
      [self sendWelcomeMessage];
      [self sendWeatherVoiceCommands];
      [self sendChangeUnitsVoiceCommand];
      [self subscribeRepeatButton];
      [self createChangeUnitsInteractionChoiceSet];
...
}
```

Now the voice command is available to the user. There is one last thing missing. We need to react when the user performs this voice command. We will do this in the method of the `OnCommand` notification.

```objc
// file SmartDeviceLinkService.m

- (void)onCommmand:(SDLOnCommand *)notification {
...
    case CMDID_CHANGE_UNITS: {
      // the user has performed the voice command to change the units
      SDLInteractionMode *mode = nil;
      if ([[notification triggerSource] isEqual:[SDLTriggerSource MENU]]) {
        mode = [SDLInteractionMode MANUAL_ONLY];
      } else {
        mode = [SDLInteractionMode BOTH];
      }

      [self performChangeUnitsInteractionWithMode:mode];
      break;
    }
...
}
```

We added a new case covering the command ID to change the units. If this button is performed, we decide what interaction mode we want to perform the interaction. We make the decision by checking how the command was triggered. In case the user has performed the command through the in-app menu, we receive the MENU trigger source. When the user uses the voice engine and says the VR command, we receive VR.

It's almost done. The user can now execute a voice command to change the units. The app will perform an interaction to request the unit type in either metric or imperial. The next step will cover how to handle the decision of the user.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-3.2
```

## Step 3: Handle interaction response

The app is now capable of performing an interaction to change the units. Let's now work with the user decision of this interaction. To do this we have to listen to the response of the `PerformInteraction` request.

```objc
// file SmartDeviceLinkService.m

- (void)onPerformInteractionResponse:(SDLPerformInteractionResponse *)response {
...
}
```

Interactions are common to be aborted by the user or rejected by the head unit. For this reason the first code we put in is to check the result code of the response. In case the interaction was not successful we will just stop here.

```objc
  if ([[SDLResult SUCCESS] isEqual:[response resultCode]] == NO) {
    return;
  }
```

Only a successful response will tell us the ID of the selected choice. We need to get the ID and check if it is one of the choices to change the units.

```objc
  NSUInteger choiceID = [[response choiceID] unsignedIntegerValue];
  if (choiceID == CHOICE_UNIT_IMPERIAL || choiceID == CHOICE_UNIT_METRIC) {
    UnitType unit;
    if (choiceID == CHOICE_UNIT_IMPERIAL) {
      unit = UnitTypeImperial;
    } else {
      unit = UnitTypeMetric;
    }
      
    [[WeatherDataManager sharedManager] setUnit:unit];
  }
}
```

In case the user selected a unit this code will change the unit configured in the data manger of the app. This is it already how to handle an interaction being performed. In addition to the choice ID you can also get the trigger source similar to voice commands.

The user can change the unit while current weather conditions are shown on the screen of the head unit. The problem here is that the screen will not be updated right now. The user has to manually repeat to see the weather conditions in the desired units. The app is capable of sending a local notification through the notification center in case the units are changed through the Settings app of the phone. If this happens the app will update the screen of the phone to the new units. We can add an observer to this notification and call the repeat method.

```objc
// file SmartDeviceLinkService.m

- (void)onProxyOpened {
  [[NSNotificationCenter defaultCenter] 
             addObserver:self 
                selector:@selector(repeatWeatherInformation) 
                    name:MobileWeatherUnitChangedNotification
                  object:nil];
...
}

- (void)onProxyClosed {
  [[NSNotificationCenter defaultCenter] 
          removeObserver:self 
                    name:MobileWeatherUnitChangedNotification
                  object:nil];
...
}
```

Now when the user changes the units by using the interaction the app will update the unit settings of the app. This will trigger the notification update that calls the method to repeat the weather information.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-3.3
```
