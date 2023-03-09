![PixelSecurity Toolkit](https://github.com/TinyPlay/PixelSecurityToolkit/raw/develop/splash.png?raw=true)

# Welcome to the Pixel Security Toolkit
This is the simple and complex security toolkit for your game with different modules and protection methods. This package contains anti-cheat tools, encrypted serializers, different ecnryption providers and other useful tools.

## Installation
Download and Import latest package from [Releases Page](https://github.com/TinyPlay/PixelSecurityToolkit/releases)

## Get Started
After installing the Security Toolkit, you need to take simple steps to integrate and configure it.

First of all, open the settings window by selecting **"Pixel Security => Settings"** in the top menu of Unity, make the necessary settings and click "Save Settings", or simply close the window.

**Next, use the code to initialize and use any of the modules:**
```csharp
SecuredMemory memoryProtector = new SecuredMemory();
PixelGuard.Instance.SetupModule<SecuredMemory>(memoryProtector);
```

**To get a module already initialized, you can use the construct:**
```csharp
SecuredMemory memoryProtector = (SecuredMemory)PixelGuard.Instance.GetModule<SecuredMemory>();
memoryProtector.DOSOMESTAFF();
```

**All done! You can use your PixelSecurity Toolkit!**

## Modules
The current version of PixelSecurity Toolkit contains modules:
* [Secured Memory Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Injection Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Speedhack Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Teleport Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Wallhack Protector](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Secured Time](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Privacy Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);
* [Terms of Service Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory);

## Object Serializers
The current version of PixelSecurity Toolkit contains different object serializers for your games:
* [JSON Object Serializer]();
* [XML Object Serializer]();
* [Binary Object Serializer]();
* [PlayerPrefs Object Serializer]();

## Encryption Classes
The current version of PixelSecurity Toolkit contains a lot of Encryption classes for your games:
* [AES Encryption]();
* [DES Encryption]();
* [XOR Encryption]();
* [Base64 Converter]();
* [MD5 Hash Module]();
* [SHA1/SHA256/SHA512 Hash Modules]();
* [RSA Encryption]();
* [xxHash Module]();

## About Us
Pixel Security Toolkit developed by TinyPlay Games.<br/>
This library is under MIT License and can be used as is.

If your game need an advanced protection you can contact us and we proud to provide your game audit and security development (co-development):<br/>
[Support Email & Consulting](mailto:hello@flowsourcebox.co)