# Section 6: Concurrent and sequential operations

SmartDeviceLink is capable of handling multiple requests at the same time. This means that an app does not need to wait for responses to continue. This works great for most use cases, but sometimes the app must wait for an operation to finish before moving on.

The steps that follow show how to use alerts, only one of which may be presented to the user at any given time. If you send multiple alert requests at once, the head unit will flicker through all of your alerts and end up showing only the last one. SmartDeviceLink will not wait until the current alert is dismissed before showing the next alert.

Your app must be capable of sending requests sequentially, enabling your app to send a list of Alert requests one by one. To do this the app must hold a list of pending requests to be sent to the head unit and it needs to listen for the right responses. To accomplish this we will use the correlation IDs of the requests and responses to identify what request should be sent next.

If you want to see the resulting code for this section, use:

```
$ git checkout section-6
```

## Step 1: Handle responses of sequential requests

Before we start sending sequential requests, we should be able to handle them. The first thing we need is a collection object to hold pending requests.

```objc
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

The dictionary will hold all requests. The key of this collection will hold the correlation ID of the responses that we are waiting for. This key will be linked to the next pending request. The following method will be used to identify the next request based on the correlation ID of the response.

```objc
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

This method gets the correlation ID of a response received from the head unit, then uses it to find the next pending request. If a request exists it will be sent to the head unit. This way you can build a dynamic chain of requests and all of them will wait until the previous request has a registered response.

The method from above must be called somewhere. Add the following line to all of the responses your app can receive. The following lines show the method for RegisterAppInterface response as an example.

```objc
// file SmartDeviceLinkService.m

- (void)onRegisterAppInterfaceResponse:(SDLRegisterAppInterfaceResponse *)response {
    [self handleSequentialRequestsForResponse:response];
...
}
```

Now the method will be called for all responses, searching automatically for the next request to be sent out. Of course the next question is how to prepare the collection. This will be handled in the following step.

To see the result of this step:

```
$ git checkout step-6.1
```

## Step 2: Method to send sequential requests 

In the preparation section we added a method to send requests with automatic handling of correlation IDs. This method is great to handle correlation IDs but it cannot be used to send requests sequentially. For that we'll need a new method.

```objc
// file SmartDeviceLinkService.m

- (void)sendRequestArray:(NSArray *)requests sequentially:(BOOL)sequential {
...
}
```

This method can be used to send requests sequentially if desired. First we need to validate if the requests array is valid.

```objc
  if (requests == nil || [requests count] == 0) {
    return;
  }
```

Now we will add the code to handle requests sequentially.

```objc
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

This code will loop through all requests in the array and pick a request along with its successor. The request will get a correlation ID which is linked with the successor. After all requests have received a correlation ID it sends the first request of the array. The chain of requests will be triggered by this first request.

```objc
  else {
    for (SDLRPCRequest *request in requests) {
      [self sendRequest:request];
    }
  }
```

To see the result of this step:

```
$ git checkout step-6.2
```

## Step 3: Sequential push notifications for weather alerts

The current functionality to show push notifications for weather alerts is not able to show more than one alert at the same time. Now, we have a mechanism to show every request sequentially. This applies to `Alert` requests, too.

```objc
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

The code above will sort all weather alerts by the expiration date but instead of using the most recent alert it will create `Alert` requests for each one. All these requests will be added to an array which will be sent sequentially. Now, the app can set all these weather alerts to be shown to the user.

To see the result of this step:

```
$ git checkout step-6.3
```
