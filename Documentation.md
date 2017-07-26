# Table of Contents
- [Gamemaster](#gamemaster)  
- [Scene Transitioning](#scene-transitioning)  
- [Camera rails](#camera-rails)  
- [Touch system](#touch-system)
- [Game Manager and touch detection / GameMaster.cs + ColliderHandler.cs](#game-manager-and-touch-detection--gamemastercs--colliderhandlercs)
  - [Interactable gameobjects / MethodCallerHandler.cs](#interactable-gameobjects--methodcallerhandlercs)  
  - [MethodCallerHandler](#methodcallerhandler)
- [Shop](#shop)
  - [Shop.cs](#shopcs)
  - [ShopItemPrefab](#shopitemprefab)
  - [ShopSlot.cs](#shopslotcs)
- [Item Class](#item-class)
- [Wine Class](#wine-class)
  - [Comparison Matrix](#comparison-matrix)
  - [Wine attribute links](#wine-attribute-links)
- [Database](#database)
  - [Database.cs](#databasecs)
  - [Json](#json)
- [Inventory](#inventory)
- [Customer system](#customer-system)
  - [Customer panel](#customer-panel)
  - [GetFinishedWines](#getfinishedwines)
- [Animations](#animations)
- [Audio](#audio)
- [Feedback System](#feedback-system)
- [Timer scripts](#timer-scripts)
- [Crush view](#crush-view)
- [Tutorial](#tutorial)
- [Player class](#player-class)
- [Save and load](#save-and-load)
- [Options and profile](#options-and-profile)
- [Graphics](#graphics)

# About
Unity version: Windows 10 x64, 5.6.1f1 (2860b30f0b54) Personal  
Soul of Wine Version: [d1a96dadf38dea439285bad99dee775e65514e4b](https://github.com/wimmalab-projects/wine-game/commit/d1a96dadf38dea439285bad99dee775e65514e4b)  

# GameMaster
- Gamemasters original design idea, was to host every bit of code, that is not necessary to appear more than once (methods inside scripts that were present in multiple gameobjects were placed in gamemaster among other things). This kinda got lost during the development and now some are there and some aren't.

# Scene transitioning
Parts: [GameMaster](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/GameMaster.cs), fadetoblacktile, [CurtainControls](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/CurtainControls.cs)
- There is only one Scene in the whole game (maybe later there will be an additional scene for main menu).   
-  Loading different "levels" is done currently with smoke and mirrors. "Level" is its own render layer inside unity and "changing level" calls a method FadeToBlack(); (inside CurtainControls script), that pulls a curtain over the main view (called "fadetoblacktile" and it must be tagged as "Curtain"), changes the camera and then fades the curtain out, giving a kind of "transitioning" effect.  
- Each camera has its own culling masks set, so that they only see what they need to see, while the other "levels" still function hidden in plain sight.

## Camera rails
Parts: [GameMaster](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/GameMaster.cs), [MainAltCamControls](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/MainAltCamControls.cs)
- Each render layer has it's own camera. These cameras can have two distinct positions inside the scene (campos1 and campos2 inside the prefab)  

  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/camPrefab.PNG)

- This rail system was implemented to give more space for the views. Changing these positions is done by calling a Transition method inside the MainAltCamControls script, where the game will lerp2d the transform position from a to b (this should probably be changed later on, as lerp feels pretty resource heavy on phones and isn't quite as smooth as we hoped)

- Camera Rail system contains two empty gameobjects, that define two distinct positions, where the camera can move into.  
- In this case, position gameobjects have same position except x axis.  
- Camera slowly moves between these two positions using mathf.lerp in its X-axis  


# Touch System  
Parts: [GameMaster](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/GameMaster.cs), [ColliderHandler](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ColliderHandler.cs),  [MethodCallerHandler](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/MethodCallerHandler.cs)

### Game Manager and touch detection / GameMaster.cs + ColliderHandler.cs
- Scene should only have a single GameManager gameobject in it. GameManager needs to be tagged as "GameManager".  
- GameMaster gameobject must have GameMaster Script attached to it as a component.  
  - GameMaster script holds all the methods from touch gameobjects.  
- GameMaster gameobject must have ColliderHandler Script attached to it as a component.  
  - ColliderHandler handles the touch input.  
  - ColliderHandler tells MethodHandlerCaller to call a method from GameMaster script.  
    - MethodCallerHandler is a component of the gameobject that is being clicked.  

### Interactable gameobjects / MethodCallerHandler.cs  
- Any gameobject that is not a part of a canvas in the scene, requires touch input. (shop, customers, scene transition buttons and so on)
- these gameobjects have MethodCallerHandler.cs attached to them as a component
- you need to set Methodname string in editor to match a method name inside GameMaster script for it to work.  

#### MethodCallerHandler

- This was thrown around to see if it could replace canvas, which it didn't do. But it is used to help in scene transitions and camera transitions.
- It just needs a methodname as a string (without parenthesis) and it sends a message to gamemaster to run that method.

# Shop
Parts: [Shop.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ShopSystem/Shop.cs), [ShopExit.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ShopSystem/ShopExit.cs), [ShopSlot.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ShopSystem/ShopSlot.cs)
- Shop is a canvas gameobject  
  - this gameobject has horizontal layout group component. It includes control child size and child force expand variables to automatically adjust the height.
- Shop gameobject has two child gameobjects called Scroll View and Info  
  - By default, scroll view has automatically generated child gameobjects for vertical and horizontal scrollbar. Horizontal scrollbar was unnecessary and was removed.  
    - Content under viewport holds all the shop items as its children and has a GridLayoutGroup component attached to it, that scales the width of the shop and sets the item positions.  
    - Info gameobject has four child gameobjects  
    - all of these objects have layout element component attached to them.  
    - SelectedItemDesc is a text UI object, that holds the text component with the item description  
    - SelectedItemImage is image UI object, that holds the image component with the item image  
    - SelectedItemName is a UI text object, that holds the text component with the item name  
    - Buy is also a UI image object, that has the BuyButton script attached to it as component  

### Shop.cs  
- Shop.cs is attached to GameManager  
- You need to drag shopcanvas item into the GameManager shop component inside the editor  
- You need to drag shopItemPrefab item into the GameManager shop component inside the editor.

### ShopItemPrefab  
- ShopItemPrefab is a canvas UI object  
- ShopItemPrefab holds shopslot script as a component  

### ShopSlot.cs  
- ShopSlot.cs is a touchmanager for shop items  
- It registers the touch in a specific shopitemprefab and tells the shop which item is selected  

# Item Class
Parts: [Item.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/Item.cs)

- Item class holds all the information that every single item has, like name, description, id and value.
- Item class is a parent of most Items in the game.
- Item class also holds the methods for adding and removing items from the stack.

# Wine Class
Parts: [GameMaster](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/GameMaster.cs), [Wine.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/Wine.cs), [ItemOurWine.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ItemOurWine.cs), [OurWine.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/OurWine.cs), [WinePrefab.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/WinePrefab.cs)
- Current iteration of Wine class has all the Aromas and Flavor gategories combined under a single enum. Single enum is used, because the database is json and writing json with nested enums would take too long.
- Aromas and flavors are also a single list instead of seperate lists for each, because tastes and scents go almost hand in hand.

  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/wines.PNG)

### Comparison matrix
- To compare our wines, we created a comparison matrix.
- Each comparison matrix is an jagged array of integers, where the first array is a number of the wine attribute and the second array is the value it holds.
- To compare our wine against the wine that our customer wants to buy, we compare these two matricies against each other and take a percentage value of the matches. The quality of the sale is based on that value. More than 85% is great, more than 50% is okay, and anything less is horrible.  

### Wine attribute links
- Intensity
    - "Strength of the aromas. How far is the glass until you recognize the aromas"
    - Fully dependant on the grape. This is preset in the database.  
- Aroma
    - Aromas come from grapes and possibly in the future, from fermentation dish and added flavors.
- Palate
    - Removed, because it requires tasting the wine.
- Sweetness
    - This is actually already in the game, but was left out, because it doesn't add any gameplay value at the moment.
    - Currently sweetness comes in three different levels and is reduced by one level for each Yeast added to fermentor. This is because the whole chemical process to make alcohol burns sugar with yeast.
- Acidity
    - "As the berry grows, both tartaric and malic acid increase in concentration until veraison, then both decrease, with malic acid decreasing at a more rapid rate."
    - This comes directly from database, same as intensity.
- Tannin
    - Tannin value is based on the contact time between the wine and grape skins. Red wines usually have higher tannins because of this.
    - This is implemented in code, where white wine is automatically low tannin, rose is medium tannin and red is high tannin.
- Body
    - Normally body is affected by many things, but in code it is stitched, from adding alcohol level and tannin level together.

    ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/wineattributeBody.PNG)
- Finish
    - Removed, because it requires tasting the wine.

# Database
Parts: [Database.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Resources/Database.cs), [Database.json](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Resources/Database.json)
### Database.cs
- There were some issues loading in the json as an array, so we had to create a wrapper for the itemcollection.
- itemcollection holds all the item types as lists, which can be combined later in to one Item array.

  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/databasecs.PNG)

### Json
- We used unity's own json utility to read in the database.json file to list our items and grapewines.
- The database includes the most common grapes.
- The data was meticulously harvested with Google and Wikipedia.
- Each database entry for VineGrape class is done twice, one for the vine and one for the grape.

  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/databasejson.PNG)

# Inventory
Parts: [Inventory.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/Inventory.cs)

- Inventory is a part of gamemaster gameobject. It holds the items from our database.
- Inventory must be a part of gamemaster becaues it is accessed with getcomponent in gamemaster.

# Customer System
Parts: [Client.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/Client.cs), [CustomerPanel.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/CustomerPanel.cs),
[GetFinishedWines.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/GetFinishedWines.cs)
- Client can be either farmer or restaurant keeper. Farmer is not currently fully implemented.
- Client class has a budget implemented for the farmer system.
- Explanation is meant for a string, that is parsed from the wine that the customer wants (not implemented)
- Client code has 3 lists for reviews. Feedback panel randomly gets one line from these lists.
- Currently there is only one wine prefab gameobject variable that is compared against the wine currently being sold. This should be a list of three wine prefabs and comparison should return the best match percentage.
- Client also stores canvas animation controllers for feedback panel.

### Customer panel
- CustomerPanel prefab is a UI panel type and it holds:
    - Image component for the background
      - Another UI panel, that is hidden with alpha. This could also be an empty gameobject.
        - CustomerImage, that is a UI Image. This will show the client that we are currently interacting with.
        - RestaurantButton, that is a UI Button. This is used as a sell button when client is a restaurant client.
          - UI Buttons automatically included text gameobject that holds the button name in a text component.
        - UI Button for FarmButton, that accepts farm clients. (Not fully implemented)
      - Scrollview as info panel. This shows the explanation for the wine our client wants.
      - Another scrollview to list all available wines, that can be sold. This is hidden unless "sell" is pressed once.
      - UI Button for exit in the top right corner  


  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/customerpanel.png)  

  ![](https://raw.githubusercontent.com/wimmalab-projects/wine-game/master/WikiAssets/customerpanel2.png)

### GetFinishedWines  
- This loads all the wines from inventory that are bottled and displays them in a list for sale.

# Animations  
- All graphics are created by Carita.
- We simply selected the sprites that we wanted to use and drag'n'drop'd them on to the scene for idle standing animations in town view.
- We needed to create different animations for canvas, because these didn't work by drag and drop.
- We created an empty canvas object, with an animator component inside it and created a new animation for each animation and recorded them one by one.
  - These animations are used in the feedback panel together with the feedback text, that the player got from their wine.

# Audio
Parts: [DestroySFX.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/DestroySFX.cs)

- DestroySFX is a simple script used in unison of sound effects. Its only job is to destroy the instantiated sound effect after it expires.
- Could be modified to get the audiosource clip length to automatically get the life time of the gameobject.

# Feedback system
Parts: [FeedbackPanel.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/FeedbackPanel.cs)

- Feedback panel is made of the parent object, that is a UI Image, ClientSprite that is a UI Image, reviewText, that is a UI Text and a UI Button for "Okay!".
- Feedback system gives the player a visual feedback from selling the wine in the form of text and an animated picture.

# Timer scripts
Parts: [PlantGround.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/PlantGround.cs) [FermentorScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/FermentorScript.cs) [ClarificationScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/ClarificationScript.cs) [BottlingScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/BottlingScript.cs)  

- Timer scripts are used to run a timer for different processes in the game.
- These processes are planting, fermenting, clarificating and bottling.
- Every script holds the custom wine gameobject except the PlantGround.cs.

### Plantground.cs
- Is attached to the wineplant gameobjects in the farm view.
- Holds a list of sprites for different states of growing.
- Sprites change after the timer reaches a certain point.

### FermentorScript.cs
- Is attached to the fermentor gameobjects in the brewery view.
- Sets the wine type of the custom wine gameobject depending on the timer value.

### ClarificationScript.cs
- Is attached to the barrel gameobjects in the brewery view.
- Changes the custom wine gameobjects "Clarity" and "Condition" states.

### BottlingScript.cs
- Is attached to the bottling machine gameobject in the brewery view.
- Changes the custom wine gameobjects "Is Bottled" state.

# Crush view
Parts: [CrushScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/CrushScriptFix.cs) [GrapeScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/grapeScript.cs) 

- Crush view is a gameobject which is used for the grape crush minigame.
- The object of the minigame is to crush a certain amount of grapes by tapping them.
    - You win if you succesfully crush 34 grapes.
        - After winning the game you are asked to name your wine.
    - You lose if 10 grapes go pass the screen.
- It includes camera, background, canvas, floor collider and spawnpoints for the grapes.
    - Canvas includes:
        - Fillable image which fills when a player crushes a grape.
        - Gameover text to inform player that he/she lost.
        - Missed text to inform player how many grapes has gone pass the screen.
        - Gamestart text that shows the instructions for the game.
        - Ready button to start the game.
        - Winename input field to name your wine.
    - Floor collider is used to destroy the grapes that have gone pass the screen.
    - There are 4 spawnpoints at the top of the screen. The grapes spawn in these randomly and start falling down.
    
### CrushScript.cs
- CrushScript.cs is script attached to Crush view.
- It is used to run the grape crush minigame.
- Drag all the UI elements from the Crush view canvas to this script.
- Drag the grape prefab to this script.
- Destroys all the remaining grapes on the screen after the game is over.

### GrapeScript.cs
- Is attached to the grape prefab.
- Holds a method to detect collision to the floor collider.
- Raises the missed grapes count.
    
# Tutorial
Parts: [Dialogue.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/DialogueTest.cs)

- Tutorial dialogue is a once time process in the game which helps the player go through all the steps in the game.

### Dialogue.cs
- Is poorly written and can be simplified **ALOT**
- Is attached to GameMaster.cs.
- Is used to run the tutorial for the game.
- Only runs when the game is started the first time.
- Is destroyed after completing once.
- Appears again only if the player deletes the save file.

# Player class
Parts: [Player.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/Player.cs)

- Static, non-monobehaviour class.
- Is used to hold the player data.
    - Name, experience, level and money.

# Save and load
Parts: [SaveLoadScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/SaveLoadScript.cs)

- The game saves the users progression everytime he quits the application, or puts it to background.
- Loads the savefile when player enters the app again.
- Saveable data:
    - Timers
    - Custom wines
    - Player data
    - Inventory
    - Tutorial completion
    
### SaveLoadScript.cs
- Is attached to GameMaster.cs
- Is used to save and load game data.
- Creates .dat file which contains the saved data.
- Uses binaryformatting to create save data.
- Contains serializable classes that are saved.
    - TimerData
    - PlayerData
    - InventoryData
    - Tutorialdata

# Options and profile
Parts: [OptionsScript.cs](https://github.com/wimmalab-projects/wine-game/blob/master/Assets/Scripts/OptionsScript.cs)

### Options canvas
- Has options menu where the player can toggle music and delete save file
- It also contains player profile

### OptionsScript.cs
- Is attached to Options Canvas
- Drag all the UI gameobjects in the options canvas to this script
- Is used to display and hide the options canvas, quit the application, toggle the music and delete the save file. 

# Graphics

- The game's graphics were made with Adobe Photoshop CC. 
- Here are the pixel sizes for the items:
    - 16x16 or 32x32 were used to make patterns such as the grass, ground, walls and floors.
    - 100x100 canvas was used when making the characters, but their actual size is somewhere around 90x50.
    - Backgrounds were made using a 224x412 canvas, and the width was doubled when making a background that would slide on screen.
    - Sprout sprites were 44x32 pixels and inventory items 30x30 pixels.
    - Application icon is a standard 128x128 pixels.
- Character animations were made as frame animations on Unity.
