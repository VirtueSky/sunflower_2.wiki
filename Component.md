# What
- Some components support
# Component

## `HandleAnimancerComponent`
- Play animation by `Animancer`

```csharp

void PlayAnim(ClipTransition clip, Action _endAnim = null, float _durationFade = .2f, FadeMode mode = default)

```
- `PauseClip`

```csharp

void PauseClip(ClipTransition clip)

```

- `PauseAll`

```csharp

void PauseAll()

```

- `StopClip`

```csharp

void StopClip(ClipTransition clip)

```
- `StopAll`

```csharp

void StopAll()

```

- Example
```csharp

    private HandleAnimancerComponent handleAnimancerComponent;
    public ClipTransition animIdle;

    public void PlayAnimIdle()
    {
        handleAnimancerComponent.PlayAnim(animIdle);
    }

    public void PauseAnimIde()
    {
        handleAnimancerComponent.PauseClip(animIdle);
    }

    public void PauseAllAnim()
    {
        handleAnimancerComponent.PauseAll();
    }

    public void StopIdle()
    {
        handleAnimancerComponent.StopClip(animIdle);
    }

    public void StopAllAnim()
    {
        handleAnimancerComponent.StopAll();
    }

```

## `AnimatorSkeletonComponent` & `AnimatorSkeletonUIComponent`

- `Init` before use

```csharp

void Init()

```
- `Initialize`

```csharp

void Initialize(bool reload = false)

```
- `ChangeAnimationName`
```csharp
void ChangeAnimationName(string animationName)
```

- `FlipX` & `FlipY`
```csharp
void FlipX(bool isFlipX = false)
void FlipY(bool isFlipY = false)
```
- `ChangeDataAsset`
```csharp
void ChangeDataAsset(SkeletonDataAsset dataAsset);
```
- `AddAnimation`
```csharp
void AddAnimation(int trackIndex, string animationName, bool loop, float timeDelay = 0)
```
- `PlayAnimation`
```csharp
async UniTask<TrackEntry> PlayAnimation(int trackIndex, string animationName, bool loop = false, float speed = 1)
```
- `RegisterEvent`
```csharp
 void RegisterEvent(string eventName, Action actionEvent = null)
```
- `StopAnimation`
```csharp
void StopAnimation()
```
## `SkinSkeletonComponent` & `SkinSkeletonUIComponent`

- `Init` before use
```csharp
void Init()
```
- `MixSkin` Add more skin to the current skin
```csharp
void MixSkin(string mixSkinName)
void MixSkin(List<string> listMixSkinName)
```
- `MixNewSkin` Create a new skin then setup
```csharp
void MixNewSkin(string mixSkinName)
void MixNewSkin(List<string> listMixSkinName)
```
- `SetSkin` Setup a new skin
```csharp
void SetSkin(string skinName)
```

## `BounceComponent`
- Auto loop bounce
## `Buoyancy2DComponent` & `BuoyancyComponent`
- Support buoyancy in 2D and 3D
## `EffectAppearComponent`
- Support appear when `OnEnable()`
## `EffectZoomInOutComponent`
- Support loop zoom in out when `OnEnable()`
## `MoveComponent`
- Support move by point
- Move on awake
- Stop Move
```csharp
void StopMoving()
```
- Resume move
```csharp
void ResumeMoving()
```
## `RotateComponent`
- Support rotate when awake
- Rotate along the x, y or z axis
- Reverse rotation
### `TimeRemainingComponent`
- Support get time remaining
- `InitTargetTime` after use
```csharp
void InitTargetTime() // Use the value input from the inspector to init
void InitTargetTime(int year, int month, int day, int hour, int minute, int second)
```
- `GetTimeRemaining`
```csharp
TimeSpan GetTimeRemaining()
```

### `FollowTargetComponent`

- Support this game object follow to the target game object
- Follow types including: SetPosition, Lerp, SmoothDamp
- Follow direction included: XYZ, XY, XZ, YZ, X, Y, Z