If the data is numbers (int or float, 32 or 64 bit), it is encoded head-to-tail without any separator characters.

If the data is strings, it should be encoded in ASCII, with separators of `0x1F`.

The number of entries is counted, and the total should be evenly divisible by the number of columns. 

The final character should be `0x03`, EOT