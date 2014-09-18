# Data types #

Several data types are used in this proposal of new specification. [C variable types](http://en.wikipedia.org/wiki/C_variable_types_and_declarations) are used for description of data types. Each data type has identifier, name and C equivalent.

* `1`, *uint8*: unsigned char
* `2`, *uint16*: unsigned short
* `3`, *uint32*: unsigned int
* `4`, *uint64*: unsigned long int
* `5`, *real16*: [half float](http://en.wikipedia.org/wiki/Half_precision_floating-point_format)
* `6`, *real32*: float
* `7`, *real64*: double
* `8`, *string8*: unsigned char, array of chars without terminating char '\0'

## Strings ##

It is possible to use string in specification of verse protocol and protocol itself. String is preceded by the length of the string. First byte of _string8_ represents length of this string:

    +---+---+---+---+
    | 3 | j | o | e |
    +---+---+---+---+

Maximal length of _string8_ is 255 characters. The string is stored without terminating character '\0'. For example: _string8_ is used for sending username and password in USER_AUTH_REQUEST packets.