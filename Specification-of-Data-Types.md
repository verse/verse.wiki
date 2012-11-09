# Data types #

Several data types are used in this proposal of new specification. [C variable types](http://en.wikipedia.org/wiki/C_variable_types_and_declarations) are used for description of data types:

* *int8*: signed char
* *uint8*: unsigned char
* *int16*: signed short
* *uint16*: unsigned short
* *int32*: signed int
* *uint32*: unsigned int
* *int64*: signed long int
* *uint64*: unsigned long int
* *real16*: [half float](http://en.wikipedia.org/wiki/Half_precision_floating-point_format)
* *real32*: float
* *real64*: double
* *string8*: unsigned char, array of chars without terminating char '\0'

## Strings ##

It is possible to use string in specification of verse protocol and protocol itself. String is preceded by the length of the string. First byte of _string8_ represents length of this string:

    +---+---+---+---+
    | 3 | j | o | e |
    +---+---+---+---+

Maximal length of _string8_ is 255 characters. The string is stored without terminating character '\0'. For example: _string8_ is used for sending username and password in USER_AUTH_REQUEST packets.