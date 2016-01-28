Here is a list of our most frequently asked questions. Please refer to this when using the wiki and help us by asking your own questions in the comments.

## Where to test the iOS Player SDK?
The iOS Player SDK comes with a test project that allows you to play with the embed size, query parameters, etc.
The source code of the demo is here: https://github.com/dailymotion/dailymotion-player-sdk-ios/tree/master/test-project

## How to autoplay videos?
Just pass the `autoplay=1` query parameter when loading a video.
These two methods are available to load a video with parameters:
```
// To get an instance of the player
- (id)initWithVideo:(NSString *)videoId params:(NSDictionary *)params;
// To load a new video in an existing player
- (void)loadVideo:(NSString *)videoId withParams:(NSDictionary *)params;
```
Here are examples of both methods with the autoplay parameter provided:
```
// To get an instance of a player with autoplay
DMPlayerViewController *player = [[DMPlayerViewController alloc] initWithVideo:@"x4v4jp" params:@{@"autoplay": @1}];
// To load a new video in an existing player
[player loadVideo:@"x4v4jp" withParams:@{@"autoplay": @1}];
```