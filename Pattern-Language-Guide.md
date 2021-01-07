# Pattern Language

The Pattern Language is ImHex custom built programming language used to create binary patterns/templates. These patterns are applied to a binary data in order to parse it and display the decoded values neatly in a tree-hierarchy. The syntax follows the the same style as other C-like languages and is therefore easy to read, understand, learn and use.
This document is meant as an overview of all the features the Pattern Language has. 

## Table of Contents

## Built-in Types

Built-in types are the fundamental types used in the language. Supported are various unsigned types, signed types, floating point types as well as a few special types.

Unsigned Types: `u8`, `u16`, `u32`, `u64`, `u128`
Signed Types: `s8`, `s16`, `s32`, `s64`, `s128`
Floating point Types: `float`, `double`
Special Types: `char`, `bool`

Unsigned and signed types denote their size in bits in the name of the type. `s8` is 1 byte long, `u32` is 4 bytes long and so on.
Floating point types use the same sizes and encodings as their host system which in most cases is 32 bit for floats and 64 bit for doubles with the IEEE 754 encoding.
The special types `char` and `bool` are both one byte long and for the most part the same as `s8` and `u8`. The only difference is, they produce a more relevant output in the pattern data view.

## Variable Placements

To get started with extracting data from binary data, variables need to be defined and they need to be placed at some offset within the data.
This is done using the following syntax:
```cpp
<type> <variableName> @ <expression>;

// Example
u32 headerMagic @ 0x00;
s8 type @ 0x1234;
```

Doing this will cause 4 bytes at address `0x00` to `0x03` to be parsed as an unsigned 32 bit value and 1 byte at offset `0x1234` to be parsed as an unsigned 8 bit value. These results will then be displayed in the Pattern Data View within ImHex.

![Variable Placement](https://puu.sh/H4LDd/7a505816c8.png)

## Arrays

Arrays are used to parse a list of values that all share the same type and are placed contiguously in memory.
To place an array at a specific offset, again the variable placement syntax may be used in combination with the array syntax.
```cpp
<type> <variableName>[<expression>] @ <expression>;

// Example
u32 ids[0x100] @ 0x50;
```

This will cause a new branch node to appear which contains the decoded values of all entries within the array.

![Arrays](https://puu.sh/H4LJc/2702c5d94b.png)

## Structs

Structs can be used to group multiple types together in order to form a new type. All members of the struct will be placed right after each other in memory with no padding inserted between them. Therefore the size of the complete struct will be the sizes of all members summed up.
```cpp
struct <typeName> {
  <variableDeclaration>
  ...
};

// Example
struct Header {
  u8 magic[4];
  u32 type;
  bool flag;
};

Header header @ 0x00;
```

This code will create a new type named `Header` which again may be placed at any point in memory using the variable placement syntax. Multiple structs can also be nested to create more complex types all of which create a new branch node in the Pattern Data View.

![Struct](https://puu.sh/H4LSb/071a6aacf4.png)

## Unions

Syntactically, unions look and work exactly the same as structs. The difference however is that all members are placed at the same address on top of each other in contrast to the struct where all members are placed after each other (The same as in C/C++). Therefore the size of the union will be the size of the biggest member within in union.

```cpp
union <typeName> {
  <variableDeclaration>
  ...
};

// Example
union Color {
  u32 rgba;
  u8 components[4];
};

Color color @ 0x100;
```

![Union](https://puu.sh/H4LY2/0d40d2ac34.png)

## Enums

Enums are types whose value is restricted to a distinct number of values. When placed in memory, the Pattern Data View will show the relevant enum entry name instead of the numerical value. 

Every enum has an underlying type which is used to specify the size of the enum when placed in memory. `u32` will create a 4 byte enum, `s8` will create a 1 byte enum.

Every enum entry can be set to a distinct value using the `<identifier> = <expression>` syntax as seen below. If no value is specified for an entry, it's value will be the value of the last entry plus one. Counting starts at zero.

```cpp
enum <typeName> : <builtinTypeName> {
  <enumEntry>
  ...
};

// Example
enum Architecture : u8 {
  x86 = 0x20,
  x64, // Value 0x21
  ARM32 = 0x35,
  ARM64 // Value 0x36
};

Architecture arch @ 0x100;
```

![Enum](https://puu.sh/H4Mx6/c1761deddd.png)

## Bitfields

If you're trying to parse a region of memory that is not aligned to the usual 8 bit boundaries or has variables that are smaller than one 8 bits (such as bit flags), a bitfield can be used.
Bitfields allow variables to be specified with a custom number bits used. This is done by using the `<identifier> : <expression>` syntax where the identifier before the colon specifies the field name and the expression after the colon the size of the field in bits.
There is no padding inserted between members, however the size of the entire bitfield will be rounded up to the next 8 bit boundary.

```cpp
bitfield <typeName> {
  <bitfieldEntry>
  ...
};

// Example
bitfield Permission {
  r : 1;
  w : 1;
  x : 1;
};

Permission perm @ 0x20;
```

![Bitfields](https://puu.sh/H4MC9/24980dcaae.png)