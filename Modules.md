# About Modules
Pixel Security Toolkit contains a number of different modules for security, data management, as well as preventing cheating in your game.
You can connect modules on demand, only the modules you need at the moment.

## Add Module in the Game
In order to plug a module into the game, you must add it via the Generic method of the main **PixelGuard** class:
```csharp
PixelGuard.Instance.SetupModule<MODULE_CLASS>(new MODULE_CLASS(MODULE_OPTIONS));
```

For Example:
```csharp
SecuredMemory.ModuleOptions moduleSettings = new SecuredMemory.ModuleOptions{};
PixelGuard.Instance.SetupModule<SecuredMemory>(new SecuredMemory(moduleSettings));
```

## Get Module

## Remove Module

# Modules
Pixel Security Toolkit contains a lot of different modules for Anti-Cheat, Data Protection, UI Management etc.

**Current Modules list in the Toolkit:**
* sss
* sss

## Secured Memory

## Injection Protector

## Speedhack Protector

## Teleport Protector

## Wallhack Protector

## Secured Time

## Privacy Module

## Terms of Service Module

# Write own modules
