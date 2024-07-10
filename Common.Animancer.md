## Common.Animancer

- `PlayAnim`
```csharp
AnimancerComponent PlayClip(this AnimancerComponent animancerComponent, ClipTransition clip,
            Action _endAnim = null, float _durationFade = .2f, bool isCheckPlayingClip = true,
            FadeMode mode = default)
```
- `PauseClip`
```csharp
// Freeze a single animation on its current frame:
AnimancerComponent PauseClip(this AnimancerComponent animancerComponent, ClipTransition clip)
```
- `PauseAll`
```csharp
// Freeze all animations on their current frame
AnimancerComponent PauseAll(this AnimancerComponent animancerComponent)
```
- `StopClip`
```csharp
// Stop a single animation from affecting the character and rewind it to the start
AnimancerComponent StopClip(this AnimancerComponent animancerComponent, ClipTransition clip)
```
- `StopAll`
```csharp
// Stop all animations from affecting the character and rewind them to the start
AnimancerComponent StopAll(this AnimancerComponent animancerComponent)
```
Example
```csharp
   public AnimancerComponent animancerComponent;
   public ClipTransition clip;

   public void PlayAnimation()
   {
       animancerComponent.PlayAnim(clip);
   }
   public void PauseAnimation()
   {
       animancerComponent.PauseClip(clip);
   }

   public void PauseAllAnimation()
   {
       animancerComponent.PauseAll();
   }

   public void StopAnimation()
   {
       animancerComponent.StopClip(clip);
   }

   public void StopAllAnimation()
   {
       animancerComponent.StopAll();
   }
```