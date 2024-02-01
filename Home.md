All BSV files must be of uniform column length - no ragged data! If this is required, the remaining columns must be filled in with a "NONE" character of some kind

A BSV file contains some number of smaller chunks, each one will get its own dedicated page as time goes on. For now, those chunks are:

 - Header
 - Data labels (optional)
 - Data

# Header
The header starts with the following signature:

`00 42 53 56 01`

The first 4 bytes are the signature, while the last is a "start of header" ASCII code

The header contains the following required fields:
 - Number of columns (encoded in 1 byte)
 - data type (1 byte - see later specification)

The number of columns can also be inferred from the length of the data labels, if they exist, so this also acts as a check to make sure the file is encoded correctly

## Data Type
Multiple data formats are supported (for now not many, but we'll add more in the future)

The layout of this field is as follows:

`[header? | 64 bit? | unused | unused | data selector (4 bits) ]`

If data labels are required, the 0x80 bit should be 1, otherwise 0

If each record should be 64 bits, the 0x40 bit should be 1, otherwise the default is 32 bits

The data selectors are listed below:

### Integer data - 0b0000
This data type has only integer numbers, and there are no separator characters between elements

### floating-point data - 0b0001
This data type has only floating point numbers, and there are no separator characters between elements.

So, examples are as follows:

32 bit packed ints, without a header:  `0x00`

64 bit packed ints, with a header:     `0xC0`

32 bit packed float, without a header: `0x01`
