## This project is for test purposes.

### Used:

1. API. For the API implementation I have been inspired by the book [iOS Apps with REST APIs](https://leanpub.com/iosappswithrest/)
2. MARVEL + TDD inspired by [qualitycoding](https://github.com/jonreid/MarvelBrowser-Swift) 
3. External DataSource for the TableViewController inspired by [BlendingCultures](https://realm.io/news/tryswift-daniel-steinberg-blending-cultures/)

**1. API**

- ApiManager -> for the WS functions, using Alamofire for the requests
- ApiRouter -> for the endpoints & params for the URLRequest
- AlamofireRequest+JSONSerializable-> with custom APIErrorCode, responseObject and responseArray returning the model object mapped with SwiftyJSON
- ResponseJSONObjectSerializable -> protocol with init function for the model objects
- XxxModel -> model mapped with SwiftyJSON

**2. TDD**

- CharacterModelTests -> using Quick & Nimble to verify the correct parsing model

**3. External DataSource**

**3.1 Generic**
- protocol DataType -> for numberOfItems, addNewItemAtIndex, deleteItemAtIndex, moveItem, ...
- extension+protocol SourceType : UITableViewDataSource -> with the dataObject (DataType) and for deleteRowAtIndexPath, ...
- class DataSource : NSObject, SourceType -> with dataObject (DataType) and for numberOfRowsInSection, cellForRowAtIndexPath to override

**3.2 Specific**
- CharacterDataSource -> for cellForRowAtIndexPath to configure the CharacterCell 
- CharacterDataType -> specific DataType [CharacterModel]