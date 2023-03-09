# About Modules
Pixel Security Toolkit contains a number of different modules for security, data management, as well as preventing cheating in your game.
You can connect modules on demand, only the modules you need at the moment.

### Add Module in the Game
In order to plug a module into the game, you must add it via the Generic method of the main **PixelGuard** class:
```csharp
PixelGuard.Instance.SetupModule<MODULE_CLASS>(new MODULE_CLASS(MODULE_OPTIONS));
```

For Example:
```csharp
SecuredMemory.ModuleOptions moduleSettings = new SecuredMemory.ModuleOptions{};
PixelGuard.Instance.SetupModule<SecuredMemory>(new SecuredMemory(moduleSettings));
```

### Get Module
**To get a module already initialized, you can use the construct:**
```csharp
SecuredMemory memoryProtector = (SecuredMemory)PixelGuard.Instance.GetModule<SecuredMemory>();
memoryProtector.DOSOMESTAFF();
```

### Remove Module
**You can also remove already installed module to your PixelSecurity Instance by this code:**
```csharp
PixelGuard.Instance.RemoveModule<SecuredMemory>();
```

### Check Module Setup
**If you need to check if a module is currently added, you can use the code:**
```csharp
bool isSetup = PixelGuard.Instance.HasModule<SecuredMemory>();
```

# Modules
Pixel Security Toolkit contains a lot of different modules for Anti-Cheat, Data Protection, UI Management etc.

**Current Modules list in the Toolkit:**
* [Secured Memory Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Injection Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Speedhack Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Teleport Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Wallhack Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Secured Time](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Privacy Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Terms of Service Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);

## Secured Memory


## Injection Protector

## Speedhack Protector

## Teleport Protector

## Wallhack Protector

## Secured Time

## Privacy Module

## Terms of Service Module

# Write own modules
