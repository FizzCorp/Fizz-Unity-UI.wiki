## Download and Import

In order to use the Fizz UI, first, add it within your project. This can be accomplished by manually downloading the unity package from the releases page or by cloning the repository and copy/paste FizzClient and FizzUI folder to your project.

## Initialize

Once you are done with importing you can use FizzService to Open/Close FizzClient instance. To do that first you need to replace appId and secret with yours in FizzService. FizzService is set to DontDestroyOnLoad so it will be available throughout the game life cycle. 

`private static readonly string APP_ID = "YOUR_APP_ID";`
`private static readonly string APP_SECRET = "YOUR_APP_SECRET";`

FizzService can also be used to Add/Remove channels.

## UI

FizzChatView is the core component which can be added to any view (fullscreen/tab/popup) and can be configured to your requirements. Like you can enable/disable Channels View, Header Bar, Input and Translations.

The prefab to FizzChatView is located under FizzUI/Resource/FizzPrefabs/FizzChatView. 

For more detailed integration you can see our samples (FizzScreen, Tabs, Popup/Guild, Landscape) located under FizzUI/Samples.