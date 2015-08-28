# Section 6: Concurrent and sequential operations

SmartDeviceLink is capable of performing multiple requests at the same time. This means that an app does not need to wait for the responses to continue. This works great for most use cases but in some cases, the app must wait for an operation to finish before moving on.

The step that shows how to use alerts is only capable to present one weather alert to the user. If you send Alert requests for all of them, the head unit would flicker through all your alerts and end up showing you the last one only. SmartDeviceLink will not wait to show the next alert until the current alert is dismissed.

Your app must be capable of sending requests sequentially. Sending requests sequentially will enable your app to send a list of Alert requests one by one. To do this the app must hold a list of pending requests to be sent to the head unit and it needs to listen to the responses your app can receive. To work with this we will use the correlation IDs of the requests and responses to identify what request has to be sent next.

If you want to have a look at the result of this section, please feel free to check out the changes to the project. Still you may not come around going through step 1 of section 1 to create the SmartDeviceLink SDK.

```
$ git checkout section-6
```

## Step 1: Handle responses of sequential requests

Before we start sending sequential requests we start with handling them. First thing needed is a collection object to hold pending requests to be sent sequentially.

```obj-c
// file SmartDeviceLinkService.m

@interface SmartDeviceLinkService () <SDLProxyListener>
...
@property NSMutableDictionary *pendingSequentialRequests;
@end
...
- (void)resetProperties {
  ...
  [self setPendingSequentialRequests:[NSMutableDictionary dictionary]];
}
```

The dictionary will hold all requests need to be sent sequentially. The key of this collection will hold the correlation ID of the response for that we are waiting for. This key will be linked to the next pending request. The following method will be used to identify the next request based on the correlation ID of the response.

```obj-c
// file SmartDeviceLinkService.m

- (void)handleSequentialRequestsForResponse:(SDLRPCResponse *)response {
  if (response) {
    NSNumber *correlationID = [response correlationID];
    SDLRPCRequest *request = [[self pendingSequentialRequests] objectForKey:correlationID];
    if (request) {
      [self sendRequest:request];
    }
  }
}
```

This method gets the correlation ID of a response received by the head unit. Using this ID it searches for the next pending request. If a request exists it will be sent to the head unit. This way you can build a dynamic chain of requests and all of them will wait until the previous request is performed.

Still there is one thing missing. The method from above must be called somewhere. Add the following line to all the responses your app can receive. The following code will show the method for RegisterAppInterface response as an example.

```obj-c
// file SmartDeviceLinkService.m

- (void)onRegisterAppInterfaceResponse:(SDLRegisterAppInterfaceResponse *)response {
    [self handleSequentialRequestsForResponse:response];
...
}
```

Now the method will be called for all responses searching for the next request to be sent out automatically. Of course the next question is how to prepare the collection. This will be handled in the next step.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-6.1
```

## Step 2: Method to send sequential requests 

In the preparation section we have added a method to send requests with automatic handling of correlation IDs. This method is great to handle correlation Ids but it cannot help to send requests sequentially. For this reason we will add a new method

```obj-c
// file SmartDeviceLinkService.m

- (void)sendRequestArray:(NSArray *)requests sequentially:(BOOL)sequential {
...
}
```

This method can be used in the app to send requests sequentially if desired. First we need to validate if the requests array is valid.

```obj-c
  if (requests == nil || [requests count] == 0) {
    return;
  }
```

Now we will add the code to handle requests sequentially.

```obj-c
  if (sequential) {
    for (NSUInteger index = 0; index < [requests count] - 1; index++) {
      // get the request to that a sequential request should be performed
      SDLRPCRequest *request = [requests objectAtIndex:index];
      // the next request that has to be performed after the current one
      SDLRPCRequest *next = [requests objectAtIndex:index + 1];

      // specify a correlation ID for the request
      [request setCorrelationID:[self nextCorrelationID]];

      // use this correlation ID to send the next one
      [[self pendingSequentialRequests] setObject:next forKey:[request correlationID]];
    }

    [self sendRequest:[requests objectAtIndex:0]];
  }
```

This code will loop through all requests in the array and pick a request and its next successor. The request will get a correlation ID that will be linked with the next successor. After all requests have got a correlation ID it starts sending the first request of the array. This chain of requests will be triggered by this first request. 

At the end we will support sending an array of concurrent request.

```obj-c
  else {
    for (SDLRPCRequest *request in requests) {
      [self sendRequest:request];
    }
  }
```

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-6.2
```

## Step 3: Sequential push notifications for weather alerts

The current functionality to show push notifications of weather alerts is not able to show more then one alert at the same time. Now, we have a mechanism to show every request sequentially. This applies to `Alert` requests, too. Sending them sequentially will result into a behavior while each alert is waiting until the previous alert is dismissed.

```obj-c
// file SmartDeviceLinkService.m
- (void)handleWeatherDataUpdate:(NSNotification *)notification {
  ...
  NSSortDescriptor *sorter = [NSSortDescriptor 
                              sortDescriptorWithKey:@"dateExpires"
                                          ascending:NO]; 
  NSArray *unknownSorted = [unknown sortedArrayUsingDescriptors:@[sorter]]; 
  NSMutableArray *requests = [NSMutableArray arrayWithCapacity:[unknownSorted count]];

  for (Alert *alert in unknownSorted]) {  
    NSString *chunk = [NSString stringWithFormat:@"%@ until %@", 
                 [alert alertTitle], [formatterSpeak stringFromDate:[alert dateExpires]]]; 
    NSMutableArray *chunks = [SDLTTSChunkFactory buildTTSChunksFromSimple:chunk]; 
                    
    // create an alert request
    SDLAlert *request = [[SDLAlert alloc] init]; 
    [request setAlertText1:[alert alertTitle]]; 
    [request setAlertText2:[formatterShow stringFromDate:[alert dateExpires]]]; 
    [request setTtsChunks:chunks]; 
    [requests addObject:request]; 
  }

  [self sendRequestArray:requests sequentially:YES];
  [[self currentKnownAlerts] unionSet:unknown];
  ...
}
```

The code above will sort all weather alerts by the expiration date but instead of using the most recent alert it will create `Alert` requests for each weather alert. All these requests will be added to an array which will be sent sequentially. Now, the app can set all these weather alerts to be known and presented to the user.

If you want to have a look at the result of this step, please feel free to check out the changes to the project.

```
$ git checkout step-6.3
```
