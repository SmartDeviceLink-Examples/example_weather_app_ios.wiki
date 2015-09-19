# Section 7: Work with files and images

Presenting textual weather conditions and forecasts can be kind of boring. It would be nice if the app could show icons for the current weather condition on the head unit. This can be done with SmartDeviceLink.

If you want to see the resulting code for this section, use:

```
$ git checkout section-7
```

# Step 1: Head unit file management

To use images, you first need to put them on the storage of the head unit. This can be done by using the PutFile request. This time, instead of creating a method that sends this request, we will create a method that returns this request without sending it. The reason we do this is simple: The PutFile request will always be followed by another request to use this new file. For example, if you want to show the current conditions you first need to send the PutFile request and after this request is finished you will need to send the Show request. This can be easily managed with sequential request operations. If you are not familiar with this please have a look at the section "Concurrent and sequential operations".

First we need a method that builds the PutFile request. This method will accept a file name, the file type and flags which specify if it is a persistent and/or a system file.

```objc
- (SDLPutFile *)buildPutFile:(NSString *)filename ofType:(SDLFileType *)type persistentFile:(BOOL)persistentFile systemFile:(BOOL)systemFile {
  SDLPutFile *request = nil;
  
  if ([self graphicsAvailable]) { 
    NSData *data = [[ImageProcessor sharedProcessor] dataFromConditionImage:filename];
    if (data) {      
      request = [[SDLPutFile alloc] init];
      [request setSyncFileName:filename];
      [request setFileType:type];
      [request setSystemFile:@(systemFile)];
      [request setPersistentFile:@(persistentFile)];
      [request setOffset:@(0)];
      [request setLength:@(0)];
      [request setBulkData:data];
    }
  }
  
  return request;
}
```

This method will use the existing image processor class, which will try to find the correct image in the image assets of the app. Then it will return this image as a data object because this is the type we require for the request. The rest of the method is straight forward, just note that this method returns nil when graphics are not available on the head unit.

This method will undo what we just did, creating a DeleteFile request to remove the file from the head unit.

```objc
- (SDLDeleteFile *)buildDeleteFile:(NSString *)filename {
  SDLDeleteFile *request = nil;
  if ([self graphicsAvailable]) {
    request = [[SDLDeleteFile alloc] init];
    [request setSyncFileName:filename];
  }
  return request;
}
```

The method will create a DeleteFile request when graphics are available and return it. You may ask yourself how to identify if a file already exist. To find this out you can send a ListFiles request, which will return the list of files you've already uploaded.

```objc
- (void)sendListFiles {
  if ([self graphicsAvailable]) {
    [self sendRequest:[[SDLListFiles alloc] init]];
  }
}
```

This method will send a request when graphics are available. The response of this method will provide the list of existing files. We should keep this list somewhere in a property.

```objc
...
@property NSMutableSet *currentFiles;
...
- (void)onListFilesResponse:(SDLListFilesResponse *)response {
  [self handleSequentialRequestsForResponse:response];
    
  if ([[SDLResult SUCCESS] isEqual:[response resultCode]]) {
    if ([response filenames]) {
      [self setCurrentFiles:[NSMutableSet setWithArray:[response filenames]]];
    } else {
      [self setCurrentFiles:[NSMutableSet set]];
    }
  }
}
```

In theory you would need to request the list every time you modify it by using one of the requests above. This delta of the list is something you already know in your app. Instead of sending ListFiles requests all day you should keep the new property updated. As PutFile and DeleteFile can be sent from any place in your app, we should modify the sendRequest method from the very beginning of this tutorial. This method should track if the app tries to send PutFile or DeleteFile requests.

```objc

@property NSMutableDictionary *currentFilesPending;
...
- (void)sendRequest:(SDLRPCRequest *)request {
  if ([request correlationID] == nil) {
    [request setCorrelationID:[self nextCorrelationID]];
  }
  
  if ([request isMemberOfClass:[SDLPutFile class]] || [request isMemberOfClass:[SDLDeleteFile class]]) {
    NSString *filename = [(id)request syncFileName];
    [[self currentFilesPending] setObject:filename forKey:[request correlationID]];
  }
        
  [[self proxy] sendRPC:request];
}
```

This new method will check if the app tries to put or delete files. If this happens it will get the file name and add it to a new property, which will hold file names with pending operations. We will need to manage the respones of these two type of requests.

```objc
- (void)onPutFileResponse:(SDLPutFileResponse *)response {
  [self handleSequentialRequestsForResponse:response];
    
  NSString *filename = [[self currentFilesPending] objectForKey:[response correlationID]];
    
  if (filename) {
    [[self currentFilesPending] removeObjectForKey:[response correlationID]];
    if ([[SDLResult SUCCESS] isEqual:[response resultCode]]) {
      [[self currentFiles] addObject:filename];
    }
  }
}

-(void)onDeleteFileResponse:(SDLDeleteFileResponse*) response {
  [self handleSequentialRequestsForResponse:response];
    
  NSString *filename = [[self currentFilesPending] objectForKey:[response correlationID]];
    
  if (filename) {
    [[self currentFilesPending] removeObjectForKey:[response correlationID]];
    if ([[SDLResult SUCCESS] isEqual:[response resultCode]]) {
      [[self currentFiles] removeObject:filename];
    }
  }
}
```

These two methods will now check for pending files. If the creation or deletion was successful, this code will update the currentFiles property. The app should now send the ListFiles request as soon as it is registered on the head unit.

```objc

- (void)onRegisterAppInterfaceResponse:(SDLRegisterAppInterfaceResponse *)response {
...
  [self sendListFiles];
}
```

The response will now set the property of the currently available files. The next steps will require this to be available as soon as possible.

To see the result of this step:

```
$ git checkout step-7.1
```

# Step 2: Set app icon

The app can now manage files on the head unit and has methods which will help us set an app icon. A single method is needed to set the app icon, but we also need to know if the file representing the app icon exists. 

```objc
...
@property BOOL isAppIconSet;
...
- (void)setAppIcon {
  if ([self graphicsAvailable] == YES && [self isAppIconSet] == NO) {
    NSString *filename = @"AppIcon.png";
    
    SDLSetAppIcon *request = [[SDLSetAppIcon alloc] init];
    [request setSyncFileName:filename];
    
    if ([[self currentFiles] containsObject:filename] == NO) {
      SDLPutFile *putfile = [self buildPutFile:filename ofType:[SDLFileType GRAPHIC_PNG] persistentFile:YES systemFile:NO];
      [self sendRequestArray:@[putfile, request] sequentially:YES];
    } else {
      [self sendRequest:request];
    }
  }
}

- (void)onSetAppIconResponse:(SDLSetAppIconResponse *)response {
  [self handleSequentialRequestsForResponse:response];
    
  if ([[SDLResult SUCCESS] isEqual:[response resultCode]]) {
    [self setIsAppIconSet:YES];
  }
}
```

This method will check if graphics are available and if the app icon is already set. Then it will create the SetAppIcon request. Before sending this request it will check if the file is already available. If not it will create the PutFile request for the app icon. Now we have two requests that must be sent sequentially. The previous section already solved this so we will use that method to send requests one by one. The app icon is uploaded as a persistent file. This means that the file remains on the head unit until you either delete it or the head unit runs out of free memory. After the first use of the icon, the app won't need to wait for the file to exist, it will be already there.

We now have the method to set the app icon but we haven't called it yet. The easiest way to do that is to set the app icon as soon as the app knows the currently available files. We will call this method in the response of the ListFiles request.

```objc
- (void)onListFilesResponse:(SDLListFilesResponse *)response {
...
  [self setAppIcon];
}
```

As soon as your app requests the list of files it will trigger a chain of operations, starting with calling the method to set the app icon. This will upload the app icon if needed and set the icon as desired.

To see the result of this step:

```
$ git checkout step-7.2
```

# Step 3: Show weather icon

This step will add the weather icon to the Show request of the current weather conditions and forecasts. First, we will create a method that helps us with this problem for Show requests.

```objc
- (void)sendShowRequest:(SDLShow *)request withImageNamed:(NSString *)filename {
...
}
```

This method will manage the Show request and add the weather icon as a graphic based on the file name specified. We start by checking if graphics are available at the head unit and if the file name was properly set.

```objc
  if ([self graphicsAvailable] && filename) {           
    SDLImage *image = [[SDLImage alloc] init];
    [image setImageType:[SDLImageType DYNAMIC]];
    [image setValue:filename];
```

Then we check if the file already exists on the head unit. If yes, we immediately send the Show request including the desired image.

```
    if ([[self currentFiles] containsObject:filename]) {
      [request setGraphic:image];
      [self sendRequest:request];
```

If the image is not available we will need to proceed another way. First we will create the PutFile request to upload the image. Then we will create a second Show request that will update the image on the screen, without modifying the rest of the head unit. Then we will send the original Show request without the image desired followed by the PutFile and the second Show request.

```
    } else {
      [self sendRequest:request];
            
      SDLPutFile *putfile = [self buildPutFile:filename ofType:[SDLFileType GRAPHIC_PNG] persistentFile:NO systemFile:NO];
      if (putfile) {
        SDLShow *showImage = [[SDLShow alloc] init];
        [showImage setGraphic:image];
        [self sendRequestArray:@[putfile, showImage] sequentially:YES];
      }
    }
```

Why are we sending two Show requests and why are we sending them with this procedure? If we sent a Show request for an image that hasn't been uploaded, the head unit would respond by saying that the image is not available. For this reason we will send the original Show request without setting the image property. Then we will send the PutFile request and a new Show request, sequentially. The second Show request will leave screen untouched except for the image region. This way your app can update the screen asynchronously while it is waiting for an image to be uploaded.

There is one thing missing in this code. We need to cover the situation when graphics are not supported or the backend didn't provide an image.

```objc
  } else {
    [self sendRequest:request];
  }
``` 

Now we will see images to be displayed on the screen. This code will be compatible with head units with or without graphic capabilities, as well as to situations when the image is or is not uploaded already. We now just need to replace the line of code to send the Show request and use the new method.

```objc
- (void)showWeatherConditions:(WeatherConditions *)conditions {
...
  //[self sendRequest:showRequest];
  [self sendShowRequest:showRequest withImageNamed:[conditions conditionIcon]];
...
}
...
- (void)showForecastAtIndex:(NSUInteger)forecastIndex fromList:(NSArray *)forecasts infoType:(InfoType *)infoType {
...
  //[self sendRequest:showRequest];
  [self sendShowRequest:showRequest withImageNamed:[forecast conditionIcon]];
...
}
```

And we are done. Now you will be able to see the right weather icons on the head unit based on the weather conditions.

To see the result of this step:

```
$ git checkout step-7.3
```

# Step 4: Weather icons in forecast interactions

You can now use images as an app icon and inside the Show request. This step will give you one more example of images, in this case being used for choice sets.

To add images to the choices we will need to modify the method that creates the interaction choice set.

```objc
- (void)createForecastChoiceSetWithList:(NSArray *)forecasts ofType:(InfoType *)infoType {
...
  NSMutableSet *filenames = [NSMutableSet set];

  for (Forecast *forecast in forecasts) {
    SDLChoice *choice = [[SDLChoice alloc] init];
    if ([self graphicsAvailable] && [forecast conditionIcon]) {
      NSString *filename = [forecast conditionIcon];
      SDLImage *image = [[SDLImage alloc] init];
      [image setImageType:[SDLImageType DYNAMIC]];
      [image setValue:filename];
    
      if ([[self currentFiles] containsObject:filename] == NO) {
        [filenames addObject:[forecast conditionIcon]];
      }
    
      [choice setImage:image];
    }
    [choice setChoiceSetID:@(CHOICESET_LIST + [[request choiceSet] count] + 1)];
...
}
```

This code extends the loop through all elements of the forecast. For each choice created it will add an image object to it and check if the image desired is already uploaded. If not, the filename of the image will be added to a set. This set is very important now. Right before we send the request to create the interaction choice set we will go through all of these missing files.

```objc
- (void)createForecastChoiceSetWithList:(NSArray *)forecasts ofType:(InfoType *)infoType {
...
    [[request choiceSet] addObject:choice];
  }
  
  NSMutableArray *requests = [NSMutableArray arrayWithCapacity:[filenames count] + 1];

  for (NSString *filename in filenames) {
    SDLPutFile *putfile = [self buildPutFile:filename ofType:[SDLFileType GRAPHIC_PNG] persistentFile:NO systemFile:NO];
    [requests addObject:putfile];
  }
    
  [requests addObject:request];

  [self setCurrentForecastChoices:[request choiceSet]];
  [self sendRequestArray:requests sequentially:YES];
}
```

This code will be right at the end of the method, extending the existing code and creating an array of PutFile requests for missing images to create the choice set. Right at the end of this array the request to create the actual choice set will be added. This array can now be sent sequentially.

Now when pressing the button to perform the interaction you will immediately see the weather condition without the need to seek through all days (or hours).

To see the result of this step:

```
$ git checkout step-7.4
```