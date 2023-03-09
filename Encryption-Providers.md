## About Providers
The Pixel Security Toolkit includes a number of providers to provide encryption and hashing in your games. You can use them without connecting any Toolkit modules.

**Current Providers List:**
* [AES Encryption](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#aes-encryption);
* [DES Encryption](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#des-encryption);
* [XOR Encryption](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#xor-encryption);
* [Base64 Converter](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#base64-converter);
* [MD5 Hash Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#md5-hashing);
* [SHA1/SHA256/SHA512 Hash Modules](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#sha-hash-modules);
* [RSA Encryption](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#rsa-encryption);
* [xxHash Module](https://github.com/TinyPlay/PixelSecurityToolkit/wiki/Encryption-Providers#xxhash-module);

### Usage
Any provider include encryption class based on *IDataEncryption* interface and may be initialized as separated object:
```csharp
AES provider = new AES(new AES.EncryptionOptions
{
    /* Provider Options */
});
```

**After initialization you can encrypt / decrypt any string or byte array:**
```csharp
provider.EncodeString(PLANE_STRING);
provider.DecodeString(ENCRYPTED_STRING);
```

## AES Encryption
This modules provide [AES algorythm](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) realisation.

**Available Options in Constructor:**
* **Password(string)** - AES Password for encryption/decryption;
* **BufferKeySize(string)** - AES Buffer Size. By default 32;
* **BlockSize(string)** - AES BlockSize for encryption/decryption. By default 256;
* **KeySize(string)** - AES KeySize for encryption/decryption. By default 256;

**Available Methods:**
* **EncodeString(string)** - Returns DES string based on plane string;
* **EncodeBinary(byte[])** - Returns DES byte array based on user byte array;
* **DecodeString(string)** - Returns string value from DES string;
* **DecodeBinary(byte[])** - Return byte array from DES byte array;

## DES Encryption
This modules provide [DES algorythm](https://en.wikipedia.org/wiki/Data_Encryption_Standard) realisation.

**Available Options in Constructor:**
* **Password(string)** - DES Password for encryption/decryption;

**Available Methods:**
* **EncodeString(string)** - Returns DES string based on plane string;
* **EncodeBinary(byte[])** - Returns DES byte array based on user byte array;
* **DecodeString(string)** - Returns string value from DES string;
* **DecodeBinary(byte[])** - Return byte array from DES byte array;

## XOR Encryption
This modules provide [XOR algorythm](https://en.wikipedia.org/wiki/Exclusive_or) realisation. You can only encrypt and decrypt string data.

**Available Options in Constructor:**
* **Password(string)** - XOR Password for encryption/decryption;

**Available Methods:**
* **EncodeString(string)** - Returns XOR string based on plane string;
* **EncodeBinary(byte[])** - Not available for XOR algorythm;
* **DecodeString(string)** - Returns string value from XOR string;
* **DecodeBinary(byte[])** - Not available for XOR algorythm;

## Base64 Converter
This modules provide [Base64 algorythm](https://en.wikipedia.org/wiki/Base64) realisation.

**Available Options in Constructor:**
No options provided

**Available Methods:**
* **EncodeString(string)** - Returns Base64 string based on plane string;
* **EncodeBinary(byte[])** - Returns Base64 byte array based on user byte array;
* **DecodeString(string)** - Returns string value from Base64 string;
* **DecodeBinary(byte[])** - Return byte array from Base64 byte array;

## MD5 Hashing
This modules provide [MD5 algorythm](https://en.wikipedia.org/wiki/MD5) realisation. You can only encrypt data, without decryption.

**Available Options in Constructor:**
No options provided

**Available Methods:**
* **EncodeString(string)** - Returns MD5 string based on plane string;
* **EncodeBinary(byte[])** - Returns MD5 byte array based on user byte array;
* **DecodeString(string)** - Not allowed for Hashes;
* **DecodeBinary(byte[])** - Not allowed for Hashes;

## SHA Hash Modules
This modules provide [SHA1/SHA256/SHA512](https://en.wikipedia.org/wiki/SHA-1) algorythm realisation. You can only encrypt data, without decryption.

**Available Options in Constructor:**
No options provided

**Available Methods:**
* **EncodeString(string)** - Returns SHA1/SHA256/SHA512 string based on plane string;
* **EncodeBinary(byte[])** - Returns SHA1/SHA256/SHA512 byte array based on user byte array;
* **DecodeString(string)** - Not allowed for Hashes;
* **DecodeBinary(byte[])** - Not allowed for Hashes;

## RSA Encryption
This modules provide [RSA algorythm](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) realisation.

**Available Options in Constructor:**
* **PublicKey(string)** - Public Key. By default RSAPublicKey;
* **PrivateKey(string)** - Private Key. By default RSAPrivateKey;

**Available Methods:**
* **EncodeString(string)** - Returns RSA string based on plane string;
* **EncodeBinary(byte[])** - Returns RSA byte array based on user byte array;
* **DecodeString(string)** - Returns string value from RSA string;
* **DecodeBinary(byte[])** - Return byte array from RSA byte array;

## xxHash Module
This module provide [xxHash algorythm](https://github.com/Cyan4973/xxHash) realisation. You can only encrypt data, without decryption.

**Available Options in Constructor:**
* **PRIME32_1(uint)** - Prime block #1. By default 2654435761U;
* **PRIME32_2(uint)** - Prime block #2. By default 2246822519U;
* **PRIME32_3(uint)** - Prime block #3. By default 3266489917U;
* **PRIME32_4(uint)** - Prime block #4. By default 668265263U;
* **PRIME32_5(uint)** - Prime block #5. By default 374761393U;
* **Length(int)** - Length of hash. By default = 16;
* **Seed(uint)** - Seed value. By default = 0;

**Available Methods:**
* **EncodeString(string)** - Returns xxHash string based on plane string;
* **EncodeBinary(byte[])** - Returns xxHash byte array based on user byte array;
* **DecodeString(string)** - Not allowed for Hashes;
* **DecodeBinary(byte[])** - Not allowed for Hashes;

## Writing your own provider
To produce your own provider you can create a new provider class in "Assets/PixelSecurity/Core/Encryption" folder based on *IDataEncryption* interface:
```csharp
namespace PixelSecurity.Core.Encryption
{
    public class YourEncryptionProvider : IDataEncryption
    {
        // Provider Constructor
        public YourEncryptionProvider(){}
        
        // Encrypt String
        public string EncodeString(string plane)
        {
            string encodedText = plane;
            return encodedText;
        }
        
        // Encrypt Byte Array
        public byte[] EncodeBinary(byte[] src)
        {
            byte[] encodedBytes = src;
            return encodedBytes;
        }
        
        // Decrypt String
        public string DecodeString(string encrypted)
        {
            string decodedText = encrypted;
            return decodedText;
        }
        
        // Decrypt Byte Array
        public byte[] DecodeBinary(byte[] src)
        {
            byte[] decodedBytes = src;
            return decodedBytes;
        }
    }
}
```