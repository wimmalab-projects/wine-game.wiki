[test](#foo)

Scene Switching

Documentation

Scene switching currently works using unity's own layers. Each "scene" is it's own layer. This way we avoid annoying loading screens during gameplay. You need to add new layer inside unity for each new "scene" you want to have (in our case farmview, breweryview and townview). Each layer requires it's own main camera. You need to set culling masks on these cameras so that they see "Everything" minus the layers of other "scenes".

Transition

Transition uses a single black sprite scaled to cover the camera and then some for padding. CurtainControls script gets the sprite renderer of the sprite and sets it alpha gradually to 1 covering the screen. Once the view is hidden with the "Curtain" currently active camera gets set to inactive and immidiately after the camera from the scene we want is set to active. Lastly, the curtain sprite renderer color alpha is returned to 0, revealing the view once again.

Touch System  
parts: GameMaster, ColliderHandler and MethodCallerHandler  

Game Manager and touch detection / GameMaster.cs + ColliderHandler.cs
- Every scene has a single GameManager gameobject in them. GameManager needs to be tagged as "GameManager".  
- GameMaster gameobject has to have GameMaster Script attached to it as a component.  
  - GameMaster script holds all the methods from touch gameobjects.  
- GameMaster gameobject has to have ColliderHandler Script attached to it as a component.  
  - ColliderHandler handles the touch input.  
  - ColliderHandler tells MethodHandlerCaller to call a method from GameMaster script.  
    - MethodCallerHandler is a component of the gameobject that is being touched.    


Interactable gameobjects / MethodCallerHandler.cs  
- Any gameobject in the scene that requires touch input. (shop, customers, scene transition buttons and so on)
- these gameobjects have MethodCallerHandler.cs attached to them as component
- you need to set Methodname string in editor to match a method name inside GameMaster script for it to work.  

Camera Rails system  
  
- Camera Rails system contains two empty gameobjects that define two distinct positions the camera can move into.  
- Position gameobjects in this case have same position except x axis.  
- Camera slowly moves between these two positions using mathf.lerp in its X-axis  

Shop

- Shop is a canvas gameobject  
  - this gameobject has horizontal layout group component in it with Height tagged in both, Control Child size and Child force expand  
- Shop gameobject has two child gameobjects called Scroll View and Info  
  - Scroll View has it's automatically generated children minus the horizontal scrollbar which i removed.  
    - Content under viewport has GridLayoutGroup component attached to it (this is where all the shop items are placed)  
  - Info gameobject has four child gameobjects  
    - all of these objects have layout element component attached to them.  
    - SelectedItemDesc is a text ui object that holds the item description  
    - SelectedItemImage is image ui object that holds the item image  
    - SelectedItemName is a ui text object that holds the item name  
    - Buy is also a ui image object that has the BuyButton script attached to it as component  
  
Shop.cs  
- Shop.cs is attached to GameManager  
- You need to drag shopcanvas item to GameManager shop component  
- You need to drag shopItemPrefab item to GameManager shop component  
  
ShopItemPrefab  
- ShopItemPrefab is a canvas ui object  
- ShopItemPrefab holds shopslot script as a component  

ShopSlot.cs  
- shopslot.cs is touchmanager for shop items  
- it registers the touch in specifig shopitemprefab and tells shop which item is selected  

Wine Class ([Example Excel sheet](https://github.com/wimmalab-projects/wine-game/raw/master/WikiAssets/example_wine_made_with_wine_class.xlsx))

# Foo