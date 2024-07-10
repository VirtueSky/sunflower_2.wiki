## Common.Tag
- `FindComponentInChildWithTag` Find component by tag
```csharp
 T FindComponentInChildWithTag<T>(this GameObject parent, string tag)
```

Example
```csharp
   public GameObject player;
   private BoxCollider _boxCollider;

   public void GetBoxColliderPlayer()
   {
       _boxCollider = player.FindComponentInChildWithTag<BoxCollider>("Player");
   }
```
- `SetLayer` Set layer for this game object
```csharp
 GameObject SetLayer(this GameObject obj, int layerIndex)
```
- `SetLayerForAllChildObject` Set layer for this game object and all child of game object
```csharp
 GameObject SetLayerForAllChildObject(this GameObject obj, int layerIndex)
```
Example
```csharp
    public GameObject player;
    public void SetLayerForAllChildPlayer()
    {
        player.SetLayerForAllChildObject(LayerMask.NameToLayer("Layer_Player"));
    }
```
- `SetTag` Set tag for this game object
```csharp
 GameObject SetTag(this GameObject obj, string tag)
```
- `SetTagForAllChildObject` Set tag for this game object and  all child of game object
```csharp
 GameObject SetTagForAllChildObject(this GameObject obj, string tag)
```
Example
```csharp
    public GameObject player;
    public void SetTagForAllChildPlayer()
    {
        player.SetTagForAllChildObject("Tag_Player");
    }
```