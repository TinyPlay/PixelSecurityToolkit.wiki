## Utils Classes
PixelSecurity Toolkit has different internal classes to provide full-featured functionality.

## PixelMono
This class provided MonoBehaviour functional for PixelGuard like **Update** and **FixedUpdate** methods.

Game Loop Functions called PixelGuard Events:
```csharp
PixelGuard.Instance.CallGameLoop(false, Time.deltaTime);
```