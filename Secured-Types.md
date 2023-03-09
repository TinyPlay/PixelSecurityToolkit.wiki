## About Secured Types
Use this types for storing your critical data in memory (like player money, health etc) and for serialization (extremly recommended to use [JSON Serializer](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Object-Serializers#json-object-serializer) with any [Encryption Provider](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers)).

**Don't forgot to initialize [Secured Memory Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Modules#secured-memory) for realtime Secured Types checking and Cheating Detection**

## Available Types
PixelSecurity Toolkit has different Secured Types. You can create your own Secured type if you need.

**List of Available Secured Types:**
- SecuredBool;
- SecuredByte;
- SecuredChar;
- SecuredColor / SecuredColor32;
- SecuredString;
- SecuredDecimal / SecuredFloat / SecuredInt / SecuredLong etc.;
- SequredQuaternion / SecuredVector2 / SecuredVector3 / SecuredVector4;
- SecuredUInt / SecuredUShort etc.

## Usage Example
```csharp
public MyClass{
    public SecuredString mySecuredString = "Example"; // Will be automatically converted to secured format. Use Secured Memory Module to detect cheating.
}
```