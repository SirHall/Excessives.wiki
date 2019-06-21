# BitWisE

## Bit Play

### BoolArrayToSingleBinaryByte

`byte BitWisE.BoolArrayToSingleBinaryByte(bool[] boolArray);`

Takes in an array of 8 booleans, and *squashes* them in one byte.

### SingleBinaryByteToBool

`bool[] BitWisE.SingleBinaryByteToBool(byte binary);`

Given a byte, will expand it and return it as an array of booleans.

### BinaryToString

`string BitWisE.BinaryToString(byte _byte);`

Given a byte, will return a string representation of that byte.

So 
```csharp
BitWisE.BinaryToString(0b01101101).WriteLine();
```
will print

> 01101101

### BinaryToString

`string BitWisE.BinaryToString(byte[] bytes);`

Given an array of bytes, will return a string representation of those bytes.

### StringToBinary

`byte BitWisE.StringToBinary(string bitString);`

Given a string of eight characters containing the characters '1' and '0', will transform the binary representation into a compacted byte.

### GetBit

`bool BitWisE.GetBit(byte bitList, int position);`

Given a byte and an index, will return true if the bit at that position is a binary '1', otherwise it will return false.


A variant exists for byte arrays, but taking a u64int as the index parameter.

`bool BitWisE.GetBit(byte[] bitList, ulong position);`


## Operations

### Crossover

`byte BitWisE.Crossover(byte byte1, byte byte2, byte mask);`
`byte[] BitWisE.Crossover(byte[] byte1, byte[] byte2, byte[] mask);`

Primarily used for genetic algorithms, will apply `byte1` to `byte2` using `mask`.

Example:
```
byte1 = 00110010
mask  = 11110000
byte2 = 10101111

res   = 00111111
```

Any '1' in `mask` will apply the bit in `byte1` at the same position to the result, whilst '0' will apply the corresponding bit from `byte2`.


## Binary Conversion

### ToBytes

Given a supported type, will return a byte array of the binary representation of that object using `BitConverter.GetBytes();`

*This is purely for convenience purposes.*

Supported types: `string byte sbyte char ushort short uint int ulong long float double`

Usage:
`yourObj.ToBytes();`

### FromBytes

Provides extension methods for transforming a byte array back into the supported primitives. (As listed above)

List of de-serialisation extension methods:

```csharp
string DecStr();
char DecChar();
ushort DecUShort();
short DecShort();
uint DecUInt();
int DecInt();
ulong DecULong();
long DecLong();
float DecSingle();
double DecDouble();
```

Usage: 
```csharp
byte[] data = (4.5).ToBytes();
originalDouble = data.DecDouble();
```

There is a special extension method provided which will return a hex representation of a byte array as a string:
```csharp
byte[] data = ((ulong)23930303).ToBytes();
data.DecHex().WriteLine();
```

The above will print out:

> BF-25-6D-01-00-00-00-00