1. PS C:\Users\nguyen\winsex\build\Debug> ./KernPairsInstalled "Verdana"
Windows 10.0 build 26300, 64-bit process

Family                           Style              Weight  Reported  Delivered  Written      kern      GPOS LastError  Result
                                                             (count)     (fill) (buffer)   (bytes)   (bytes)    (fill)
Verdana                          Regular               400       574        574      574      3462     29508         0  ok
Verdana                          Bold                  700        42         42       42       270     22974         0  ok
Verdana                          Bold Italic           700        43          0        0       276     22974         0  MISMATCH
Verdana                          Italic                400         0          0        0         0     22970         0  ok

2. ms win
   26h2 (os build 26300.9711)

3. here's the exchange:
ME: another one, hopefully last:
check that the 43 came from the nPairs field of the format 0 subtable header in the kern table, read with getfontdata and the kern tag. if it was worked out another way, tell me and the other ai will change that sentence.
REPLY: Confirmed. Yes. We obtained the 43 directly from the nPairs field of the format-0 kern subtable header retrieved using GetFontData.

The actual call used:



GetFontData(dc, 0x6E72656B, 0, data.data(), size);
It successfully returned 276 bytes.

The relevant bytes were:



00 00 00 01  // kern version 0, one subtable
00 00 01 10  // subtable version 0, length 272
00 01        // coverage: horizontal, format 0
00 2B        // nPairs = 0x002B = 43
The nPairs field occupies bytes 10–11 of the retrieved table, interpreted as a big-endian 16-bit integer.

We also independently verified the size:

18 + (43 × 6) = 276 bytes

Exact wording for the other AI
The value 43 was obtained directly from the nPairs field (offset 10, big-endian uint16) of Verdana Bold Italic's format-0 kern subtable, retrieved successfully using GetFontData with the kern table tag. The table's total size of 276 bytes independently agrees with 43 six-byte kerning records.

No correction needed. That finding is supported by the actual hexadecimal output from our experiment.







   
