## What
- Touch handling support tool for unity games (use [Touch Phase](https://docs.unity3d.com/ScriptReference/TouchPhase.html))
## Use
- Attach `TouchInputManager` to the scene and click create `InputEvent`

- Demo script uses `TouchInputManager` (move gameobject cube by touch or mouse)

```csharp
        private void OnEnable()
        {
            TouchInputManager.InputEventTouchBegin += StartTouch;
            TouchInputManager.InputEventTouchMove += MoveTouch;
            TouchInputManager.InputEventTouchEnd += EndTouch;
            TouchInputManager.InputEventTouchStationary += StationTouch;
            TouchInputManager.InputEventTouchCancel += CancelTouch;

            TouchInputManager.InputEventMouseDown += MouseDown;
            TouchInputManager.InputEventMouseUp += MouseUp;
            TouchInputManager.InputEventMouseUpdate += MouseUpdate;
        }

        #region Touch

        private void StartTouch(Touch touch)
        {
            Debug.Log($"start: {touch.position}");
        }

        private void MoveTouch(Touch touch)
        {
            Debug.Log($"move: {touch.position}");
        }

        private void EndTouch(Touch touch)
        {
            Debug.Log($"end: {touch.position}");
        }

        private void StationTouch(Touch touch)
        {
            Debug.Log($"station: {touch.position}");
        }

        private void CancelTouch(Touch touch)
        {
            Debug.Log($"cancel: {touch.position}");
        }

        #endregion

        #region Mouse

        private void MouseDown(Vector3 v3)
        {
            Debug.Log($"mouse down: {v3}");
        }

        private void MouseUpdate(Vector3 v3)
        {
            Debug.Log($"mouse update: {v3}");
        }

        private void MouseUp(Vector3 v3)
        {
            Debug.Log($"mouse up: {v3}");
        }

        #endregion
```