
# $FD VAR

`VAR` files are created by the ProDOS BASIC.system `STORE` command. They contain a snapshot of Applesoft BASIC variables at the time the command is run. They can be loaded by the `RESTORE` command.


Unless otherwise noted, multi-byte integer values are in little-endian order. But note that there are many exceptions.

## Auxiliary Type Definitions

The `VAR` file's aux type stores the address where, if the file was loaded such that variables started at that address, string variable addresses would be accurate.

This is necessary to look up the string data for any string variable defined in the file.

## Definitions

### Variable Definition

A _variable definition_ is a two-byte sequence which gives the name and type of the variable. The low 7 bits of the the bytes give the name as two ASCII characters; for a one-character variable name, an ASCII `NUL` (0) is used for the second character. The two high bits together give a two-bit code which gives the type of the variable.

The types are encoded as:
* `00` is a floating point variable (e.g. the result of `LET R = 12.34`)
* `11` is an integer variable (e.g. the result of `LET I% = 1234`)
* `01` is a string variable (e.g. the result of `LET S$ = "HELLO"`)
* `10` is a function definition (e.g. the result of a `DEF FN SQ(X) = X*X`)

For example, given the bytes `53 D4`, the low 7 bits of each give `53 54` or ASCII "ST", and the high bits are `01`, so this defines the string variable `ST$`.

### Variable Values

Variable values take a different number of bytes depending on the type.

<dl>
 <dt>Floating point value</dt>
 <dd>Floating point values are 5 bytes long.
 <dd>A one byte <b>encoded exponent</b> followed by a four byte <b>encoded mantissa</b> in big-endian order.
 <dd>The special value 0 is stored as an <i>encoded exponent</i> of 0. The remaining four bytes are all 0 as well.
 <dd>The high bit of the <i>encoded exponent</i> is the <b>exponent sign</b> (1 for +1, 0 for -1), the low 7 bits are the <b>exponent value</b> + 1. The actual <b>exponent</b> is given by: <i>exponent sign</i> * ( <i>exponent value</i> - 1 )
 <dd>The high bit of the <i>encoded mantissa</i> is the <b>mantissa sign</b> (0 for +1, 1 for -1), the low 31 bits are the <b>mantissa value</b>, as a fraction with an implicit leading 1. The actual <b>mantissa</b> is given by: <i>mantissa sign</i> * ( 1 + ( <i>mantissa value</i> / $80000000 ) )
 <dd>The variable value is given by: ( 2 ^ <i>exponent</i> ) * <i>mantissa</i>

 <dt>Integer value</dt>
 <dd>Integer values are 2 bytes long.
 <dd>The bytes encode the value as a big-endian, two's complement 16-bit number.

 <dt>String value</dt>
 <dd>String values are 3 bytes long.
 <dd>The first byte gives the string's length (0-255).
 <dd>The next two bytes give the string <b>address</b> in little-endian order. The actual string data (in ASCII form) is located in the file at offset (<i>address</i> - <i>aux type</i> + 5).
 <dd>Strings with length 0 will have an <i>address</i>, but the value is not useful.

</dl>

## VAR File Structure

The overall file structure is:
* Header (5 bytes)
* Simple variables
* Array variables
* String data

## Header

Header is 5 bytes.

|  Offset  |  Length    | Description                         |
|---------:|:----------:|:------------------------------------|
|  +$0000  |  word (2)  | Size of simple and array variables. |
|  +$0002  |  word (2)  | Size of simple variables only.      |
|  +$0004  |  byte (1)  | High byte of HIMEM when saved.      |

The two-byte word values are stored in little-endian order.

## Simple variables

Simple (i.e. non-array) variable records follow the header. Each variable record is exactly 7 bytes.

The first two bytes of a variable record are the variable definition (i.e. name and type). The meaning of the remaining 5 bytes depends on the type:

<dl>
 <dt>Floating point</dt>
 <dd>The 5 bytes give the <i>floating point value</i>.

 <dt>Integer</dt>
 <dd>The first 2 bytes give the <i>integer value</i>.
 <dd>The remaining 3 bytes are all 0.

 <dt>String</dt>
 <dd>The first 3 bytes give the <i>string value</i>.
 <dd>The remaining 2 bytes are all 0.

 <dt>Function definition</dt>
 <dd>Function definitions (i.e. the result of a statement like <code>DEF FN SQ(X) = X * X</code>) are stored in `VAR` files, but not in a useful form without the original Applesoft BASIC program. The first two bytes give the address of the function expression in the original Applesoft BASIC program; without the program, this is meaningless. The next two bytes give the address of the value of the variable named in the function definition. The last byte is leftover garbage.
</dl>

## Array variables

Array variable records follow the simple variables. The length of each record varies.

* Each array variable record starts with a two-byte _variable definition_ which gives the name and type.
* The next two bytes are a 16-bit little-endian **offset** from the start of this array variable record (i.e. two bytes before the _offset_ to the start of the next array variable record.
* The next byte is the number of dimensions. For example, given `DIM AR(6,7,8)` the number of dimensions is 3.
* Next is a sequence of two-byte values in 16-bit big-endian format which give the size of each dimension in descending order. For example, given `DIM AR(6,7,8)` the values would be 8, 7, 6.
* This is followed by the actual array values. These are ordered with the first subscript increasing first, then the second, etc. For example, given `DIM AR(6,7,8)`, the values are given for `AR(0,0,0)` then `AR(1,0,0)` and so on up to `AR(6,0,0)`, followed by `AR(0,1,0)`, `AR(1,1,0)` and so on.
* Values in arrays are not padded. So in a floating point array, each value takes 5 bytes. In an integer array, each value takes 2 bytes. In a string array, each value takes 3 bytes.

## String data

String data follows the array variables. String data is referenced by _string values_. Given the definition above, a _string value_ defines an offset into the file, which will reside in this section of the data.

Note that this section of the file may include data that is not referenced by any _string values_, if garbage collection was not performed before the file was created.

## References

* _Applesoft BASIC Programming Reference Manual_, Apple Computer, 1978, page 137.
* Ken Manly, _"DISPLAY: A ProDOS VAR File Reader"_, Nibble Magazine, January 1986, pages 76-87.
