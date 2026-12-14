
## TIFF-HUL-1

### Message
> Premature EOF

### Details
This error may be triggered by an IFD entry whose value offset is out of the file boundaries. In that case, the offset provided by JHOVE in the error report is the wrong value offset.

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_1&type=code)
* Examples: Needed

### Impact
The TIFF may be truncated or incomplete.

### Remediation
Needs review


## TIFF-HUL-2

### Message
> Tag `<tag-number>` out of sequence

### Details
This issue may be triggered if the tags are not listed in a strict ascending order. This issue is described in the following blog post:  Lindlar, Micky. “Troubles with TIFF: Tag 270 out of sequence” OPF Blogs, March 19, 2020. https://openpreservation.org/blogs/troubles-with-tiff-tag-270-out-of-sequence/.

In TIFF-hul, Rel. 1.9.5, the error might also be triggered if the number of IFD entries (i.e., fields) in the IFD header is higher than the actual number of IFD entries.

* Type: ErrorMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_2&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Low, in the case of one tag being out of sequence. It might be critical though if the error is triggered because of a wrong number of IFD entries.

### Remediation
One option is to rewrite the misplaced tag with exiftool. The process is described in the blog post mentioned in the Details section.

If the error is triggered by a wrong number of IFD entries in the IFD header, correcting that number in a hexadecimal editor may resolve the problem.

## TIFF-HUL-3

### Message
> Unknown data type

### Details
In TIFF-hul, Rel. 1.9.5, the error might be triggered if the number of IFD entries (i.e., fields) in the IFD header is higher than the actual number of IFD entries.

* Type: ErrorMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_3&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/nikon/d60/RAW_NIKON_D60.NEF), [2](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-3.md)

### Impact
Each TIFF tag has a type (like BYTE, ASCII, SHORT, ...) that determines how its content should be interpreted. Generally, if the type of a tag is set to an unknown (i.e., not defined by any specification) value its content cannot be interpreted correctly, meaning that a viewer will not be able to read data from the tag. Depending on the significance of a tag this may or may not prevent the file from being displayed.

However, since the types of the common TIFF tags are well-known from the respective specifications ([TIFF](https://www.adobe.io/content/dam/udp/en/open/standards/tiff/TIFF6.pdf) of course, but also other specifications like [XMP](https://www.adobe.com/devnet/xmp.html)) some viewers might just (silently) ignore unknown types in a TIFF file and use the correct types from the specifications instead, thus being able to display files despite this error. But obviously, this is nothing one should rely on in the long run ...

### Remediation
Options:

* In the affected IFD entry, set the type to the correct value, if necessary adapt the count value (because values of different types may differ in size), and watch out for pad bytes. This can be done in a hex editor (tedious and *very* error-prone) or with a script (slightly less tedious and error-prone), but is advisable only in simple cases.
* Copy the affected tag to itself with [ExifTool](https://exiftool.org/) (`exiftool '-XResolution<XResolution' a.tif`); in many cases this will set the correct type. (But not in all cases: some tags are not writable by ExifTool.)

If the error is triggered by a wrong number of IFD entries in the IFD header, correcting that number in a hexadecimal editor may resolve the problem.

## TIFF-HUL-4

### Message
> Value offset not word aligned: `<word-aligned-offset-value>`

### Details
TIFF 6.0 Specification, page 15: value offsets are "expected" to point to values which begin on word boundaries. Page 30: "Rows must begin on byte boundaries."

Storing data at word and byte boundaries allows CPUs to more efficiently read and process the data. When it is unaligned, CPUs can require additional attempts at reading the data.

When the parameter byteoffset=true is set in [Link to the jhove configuration byteoffset](https://jhove.openpreservation.org/modules/tiff/), this error is ignored and becomes an InfoMessage. The status also becomes "Well-Formed and valid".

* Type: ErrorMessage or InfoMessage ([configurable](https://jhove.openpreservation.org/modules/tiff/))
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_4&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/samsung/RAW_SAMSUNG_%20WB2000%20.SRW)

### Impact
Minor. Most viewers don't care and will happily display files despite this error. But of course, it still violates the TIFF specification. Further more, systems may suffer a performance penalty while reading or processing the TIFF. The penalty will depend on the architecture of the individual system, which data in the TIFF is unaligned, and how much of it there is.

### Remediation
Options:

* Add pad bytes and adapt pointers where necessary, either manually in a hex editor (tedious and *very* error-prone) or with a script.
* Write any metadata with [ExifTool](https://exiftool.org/) (either "really" or using some dummy operation like copying a tag to itself: `exiftool '-XResolution<XResolution' a.tif`); this will silently fix this error.


## TIFF-HUL-5

### Message
> Read error

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_5&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-6

### Message
> Count mismatch for tag \<tag>; expecting \<minCount>, saw \<count>

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_6&type=code)
* Examples: Needed

Each TIFF tag has a so-called *count* that determines the size of its content. The counts of some tags are fixed by the TIFF specification or other specifications, so only certain numbers are allowed for these tags' counts. For example, the ImageWidth tag is required to have a count of 1 (see [TIFF 6 specification](http://archive.org/details/TIFF6), page 34) because obviously an image must have exactly one width. This error message points out a tag whose count contradicts the count that is specified for this tag.

Note that currently (~ v1.32) JHOVE only raises this error when it encounters a tag count that is *lower* than what is expected. So it will complain about an ImageWidth tag with a count of 0, but not about one with a count of 2 or more, although that is not valid either.

### Impact
It depends; from almost no practical impact to a file that cannot be rendered.

For example, if the ImageWidth tag has a count other than 1, this clearly contradicts the specification. However, a viewer might gracefully ignore the wrong value and just assume a count of 1. As long as the actual tag *value* is correct (i.e., the tag contains exactly one width value), this file might thus be rendered without problems. But of course, there is no guarantee that a viewer will behave in this way, so the file might just as well *not* be rendered. Moreover, if the ImageWidth tag has a count of 0 because there is in fact no value (which is of course illegal) then even a robust viewer will have a hard time rendering the image correctly.

In actual practice, this random example is already a formidable mess. A TIFF file with an ImageWidth count of 1 is valid according to JHOVE and renders fine in the Windows 10 photo viewer. Setting the count to 0 results in a TIFF-HUL-6 error but still renders fine as long as there is a sensible tag value. Setting it to 2 is valid according to JHOVE 1.32 (!) but does not render in the Windows 10 photo viewer. So you see, it's complicated ...

In summary, while you might get away with this error in a robust viewer you should better try to fix it, or be confident that it really doesn't affect your file too much.

### Remediation
In some cases it helps to write a value (preferably the correct one) to the offending tag with [ExifTool](https://www.exiftool.org/). For example, if a file has an ImageWidth value (not count) of 90, then running `exiftool -ImageWidth=90 a.tif` will write this value to the tag and also set the correct count of 1.


## TIFF-HUL-7

### Message
> Type mismatch for tag \<tag>; expecting \<expected>, saw \<type>

### Details
* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_7&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/nikon/RAW_NIKON_COOLPIX_P7100.NRW), [2](https://drive.google.com/open?id=0Bxn2YxzZ-3xCMEFlUmdnWVlSNWs), [3](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-7.md)

### Impact
It depends, but at least medium.

Each TIFF tag has a type (like BYTE, ASCII, SHORT, ...) that determines how its content should be interpreted. Generally, if the type of a tag is set to the wrong value its content cannot be interpreted correctly meaning that a viewer will read nonsense from the tag.    Depending on the significance of a tag this may or may not prevent the file from being displayed.

However, since the types of the common TIFF tags are well-known from the respective specifications ([TIFF](https://www.adobe.io/content/dam/udp/en/open/standards/tiff/TIFF6.pdf) of course, but also other specifications like [XMP](https://www.adobe.com/devnet/xmp.html)) some viewers might just (silently) ignore wrong types in a TIFF file and use the correct types from the specifications instead, thus being able to display files despite this error. But obviously, this is nothing one should rely on in the long run ...

### Remediation
Options:

* In the affected IFD entry, set the type to the correct value, if necessary adapt the count value (because values of different types may differ in size), and watch out for pad bytes. This can be done in a hex editor (tedious and *very* error-prone) or with a script (slightly less tedious and error-prone).
* Copy the affected tag to itself with [ExifTool](https://exiftool.org/) (`exiftool '-XResolution<XResolution' a.tif`); in many cases this will set the correct type. (But not in all cases: some tags are not writable by ExifTool.)


## TIFF-HUL-8

### Message
> Type mismatch for tag \<tag>; expecting \<type1> or ,\<type2>, saw \<type>

### Details
* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_8&type=code)
* Examples: [1](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-8.md)

### Impact
Same as [TIFF-HUL-7](https://github.com/openpreserve/jhove/wiki/TIFF-hul-Messages#tiff-hul-7).

### Remediation
Same as [TIFF-HUL-7](https://github.com/openpreserve/jhove/wiki/TIFF-hul-Messages#tiff-hul-7).


## TIFF-HUL-9

### Message
> Invalid GeoKeyDirectory tag

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_9&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-10

### Message
> GeoKey \<key> out of sequence

### Details
Needs review

* Type: TiffException 
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_10&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-11

### Message
> Undocumented TIFF tag ShadowScale (50739)

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_11&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-12

### Message
> Unknown TIFF IFD tag: \<tag>

### Details
An IFD tag of the given type was found but ignored because the module is currently unaware of how to interpret the tag's data.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_12&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
The module is unable to inspect the contents of the IFD tag.

### Remediation
To request support for an unrecognized IFD tag, please report it to the project.


## TIFF-HUL-13

### Message
> Read error for tag \<tag>

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_13&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-14

### Message
> Invalid or ill-formed XMP metadata

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_14&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-15

### Message
> Unknown Exif Interoperability IFD tag

### Details
Needs review

* Type: ErrorMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_15&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-16

### Message
> Read error for tag \<tag>

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_16&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-17

### Message
> Unknown GPSInfo IFD tag

### Details
Needs review

* Type: ErrorMessage 
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_17&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-18

### Message
> Read error for tag \<tag>

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_18&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-19

### Message
> Read error for tag \<tag>

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_19&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-20

### Message
> No TIFF header: \<char0> \<char1>

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_20&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-21

### Message
> No TIFF magic number: \<magic>

### Details
The header is 8 bytes long, the magic bytes contain of the number 42 and the description of the byte order that serves to identify the format because of internal signatures. Plus, there is an offset of the first IDF (Image File Directory).

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_21&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-22

### Message
> No TIFF header: \<char0> \<char1>

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_22&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-23

### Message
> No TIFF magic number: \<magic>

### Details
Needs review

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_23&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-24

### Message
> Strips and tiles defined together

### Details
TIFF 6.0 Specification, p. 103, chapter "Strips and tiles".

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_24&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-25

### Message
> Neither strips nor tiles defined

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_25&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-26

### Message
> StripOffsets not defined

### Details
* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_26&type=code)
* Examples: [1](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-26.md)

### Impact
The StripOffsets tag tells viewer software where exactly the actual image data is located in a TIFF file. Without this information it is next to impossible to render the file.

### Remediation
In general, this error can only be fixed by manual analysis and repair - if at all.


## TIFF-HUL-27

### Message
> StripByteCounts not defined

### Details
* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_27&type=code)
* Examples: [1](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-27.md)

### Impact
Image data in a TIFF file can be organized in separate chunks of bytes called strips. The StripByteCounts tag records the size of each strip (i.e., the number of bytes in it). This information is required to correctly render the file, so if this tag is missing this is (apart from violating the TIFF specification, according to which this tag is required) a serious problem. However, TIFF viewer software *might* still be able to render the image because the missing StripByteCounts data can sometimes be calculated based on information present in other TIFF tags - this is nothing one should rely on though.

### Remediation
In general, this error can only be fixed by manual analysis and repair.


## TIFF-HUL-28

### Message
> StripOffsets inconsistent with StripByteCounts: \<len> != \<stripByteCounts.length>

### Details
This error message is triggered when tags 273 (StripOffsets) and 279 (StripByteCounts) do not agree on the number of values, i.e., on the number of strips, contained in the image. Consistency and accuracy of both tags are essential to parse and display the image data.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_28&type=code)
* Examples: `stripoffsets-short-1.tif` from the files attached to [this issue](https://github.com/exiftool/exiftool/issues/52)

### Impact
Middle to critical, as the image may be partially or entirely unreadable. Impact is described in the following blog post:  Lindlar, Micky. “Troubles with TIFF: StripOffsets Inconsistent with StripByteCounts.” OPF Blogs, April 12, 2020. https://openpreservation.org/blogs/troubles-with-tiff-stripoffsets-inconsistent-with-stripbytecounts/.

### Remediation
In some cases, if the image strips data is stored contiguously, it might be possible to fix the file. The fix is described in the following blog post: Caron, Bertrand. “When Stars and Strips Align: Fixing the StripOffsets TIFF Tag.” OPF Blogs, July 30, 2025. https://openpreservation.org/blogs/when-stars-and-strips-align-fixing-the-stripoffsets-tiff-tag/.


## TIFF-HUL-29

### Message
> Invalid strip offset

### Details
This error is usually returned when a strip offset is invalid, e.g., because it is greater than the file's last offset.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_29&type=code)
* Examples:
  * [1](http://www.rawsamples.ch/raws/hasselblad/RAW_HASSELBLAD_IXPRESS_CF132.3FR)
  * `stripoffsets-short-1.tif` from the files attached to [this issue](https://github.com/exiftool/exiftool/issues/52)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-30

### Message
> TileWidth not defined

### Details
TIFF 6.0 Specification, p. 109: datatype "short", has to be defined with a multiple of 8.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_30&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-31

### Message
> TileLength not defined

### Details
TIFF 6.0 Specification, p. 109: datatype "short", has to be defined with a multiple of 8.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_31&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/leaf/RAW_APTUS_75.MOS)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-32

### Message
> TileOffsets not defined

### Details
TIFF 6.0 Specification, p. 109, data type Long, length number of tiles.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_32&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-33

### Message
> TileByteCounts not defined

### Details
TIFF 6.0 Specification, p. 109, data type Long, length number of tiles.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_33&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-34

### Message
> TileWidth not a multiple of 16: \<tileWidth>

### Details
TileWidth must be a multiple of 16. This restriction improves performance in some graphics environments and enhances compatibility with compression schemes such as JPEG. TIFF 6.0 Specification, p. 67.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_34&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/leaf/RAW_APTUS_75.MOS)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-35

### Message
> TileLength not a multiple of 16: \<tileLength>

### Details
TileLength must be a multiple of 16 for compatibility with compression schemes such as JPEG. TIFF 6.0 Specification, p. 68.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_35&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-36

### Message
> Insufficient values for TileOffsets: \<tileOffsets.length> \< \<spp\_tpi>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_36&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-37

### Message
> Insufficient values for TileByteCountts: \<tileByteCounts.length> \< \<spp\_tpi>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_37&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-38

### Message
> Insufficient values for TileOffsets: \<tileOffsets.length> \< \<tilesPerImage>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_38&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-39

### Message
> Insufficient values for TileByteCounts: \<tileByteCounts.length> \< \<tilesPerImage>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_39&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-40

### Message
> PhotometricInterpretation and NewSubfileType must agree on transparency mask

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_40&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-41

### Message
> For transparency mask BitsPerSample must be 1

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_41&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-42

### Message
> For PhotometricInterpretation, SamplesPerPixel must be >= 1, equals \<samplesPerPixel>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_42&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-43

### Message
> For PhotometricInterpretation, SamplesPerPixel must be >= 3, equals \<samplesPerPixel>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_43&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-44

### Message
> ColorMap not defined for palette-color

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_44&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-45

### Message
> For palette-color SamplesPerPixel must be 1:  \<samplesPerPixel>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_45&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-46

### Message
> Insufficient ColorMap values for palette-color: \<colormapBitCodeValue.length> \< \<len>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_46&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-47

### Message
> CellLength tag not permitted when Threshholding not 2

### Details
The Threshholding tag applies to black and white images representing shades of grey. It is used to specify which technique was used to convert from shades of grey to black and white. If it was an ordered dither or halftone technique, the cell length and cell width of the matrix used should be specified. If no dithering or halftoning method was used (value of Threshholding = 1) or if the method used was a randomized process (value of Threshholding = 3), tags Cell width (264) and Cell length (265) are not applicable and should not be used.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_47&type=code)
* Examples: [JAGUAR.TIF](https://github.com/openpreserve/format-corpus/blob/master/jhove-errors/TIFF-HUL-47/JAGUAR.TIF)

### Impact
Needs review

### Remediation
CellLength and CellWidth tags can be deleted from the image with exiftool by running `exiftool -CellWidth= -CellLength= myImage.tiff`. If the TIFF tags do not apply to the image (e.g., if the image is not black and white), the Threshholding tag can also be deleted. Nevertheless, ignoring the error is probably a better approach unless a negative impact is identified.


## TIFF-HUL-48

### Message
> DotRange out of range specified by BitsPerSample

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_48&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-49

### Message
> JPEGProc not defined for JPEG compression

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_49&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/canon/g9/RAW_CANON_G9.CR2)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-50

### Message
> SamplesPerPixel-ExtraSamples not 1 or 3: \<samplesPerPixel> - \<len>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_50&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-51

### Message
> BitsPerSample not 8 or 16 for CIE L\*a\*b\*

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_51&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-52

### Message
> XClipPathUnits not defined for ClipPath

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_52&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-53

### Message
> Invalid DateTime length: \<dateTime>

### Details
The date and time format must be "YYYY:MM:DD HH:MM:SS", which is 20 characters long, including a final null byte. In this case, the value is not 20 ASCII characters long.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_53&type=code)
* Examples: Needed

### Impact
Minor, as far as we know. The only impact would be that some tools would not be able to parse the date and would not return it.

### Remediation
Needs review


## TIFF-HUL-54

### Message
> Invalid DateTime separator: \<dateTime>

### Details
The date-time format is incompatible with the baseline TIFF specification.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_54&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
TIFF date formatting could be corrected using ExifTool.


## TIFF-HUL-55

### Message
> Invalid DateTime digit: \<dateTime>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_55&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-56

### Message
> Invalid DateTime digit: \<dateTime>

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_56&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-57

### Message
> Premature EOF

### Details
Needs review

* Type: IOException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_57&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/nikon/RAW_NIKON_D5000.NEF)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-58

### Message
> No IFD in file

### Details
An IFD (Image File directory) is mandatory in each TIFF file.

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_58&type=code)
* Examples: Needed

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-59

### Message
> IFD offset not word-aligned: \<next>

### Details
TIFF 6.0 Specification, page 13: "The [first IFD] may be at any location in the file after the header but _must begin on a word boundary_."

Storing data at word boundaries allows CPUs to more efficiently read and process the data. When it is unaligned, CPUs can require additional attempts at reading the data.

When the parameter byteoffset=true is set in [Link to the jhove configuration byteoffset](https://jhove.openpreservation.org/modules/tiff/), this error is ignored and becomes an InfoMessage. The status also becomes Well-Formed and valid.

* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_59&type=code)
* Examples: Needed

### Impact
Systems may suffer a performance penalty while reading or processing the TIFF. The penalty will depend on the architecture of the individual system, which data in the TIFF is unaligned, and how much of it there is.

### Remediation
Needs review


## TIFF-HUL-60

### Message
> More than 50 IFDs in chain, probably an infinite loop

### Details
* Type: TiffException
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_60&type=code)
* Examples: [1](https://github.com/marhop/literate-binary/blob/master/examples/tiff/jhove/tiff-hul-60.md)

### Impact
A TIFF file must have at least one IFD, or Image File Directory; this is the central data structure of every image. While many TIFF files have exactly one IFD, it is possible to include multiple IFDs in the same file. This is used for example to implement multi page TIFF files (e.g., scanned documents) where each page has its own IFD. The IFDs in this case form a linked list starting from the first IFD like this: `IFD0 → IFD1 → IFD2 → ...` However, if any IFD in this list does not link to its successor but to a previous IFD (e.g., `IFD2 → IFD0`) or to itself (e.g., `IFD0 → IFD0`) this creates an infinite loop of IFDs which can easily confuse TIFF viewer software, up to the point where the image(s) will not be rendered.

However, while an actual infinite loop of IFDs is definitely a problem (and also a violation of the TIFF specification because creating such a loop requires the same pointer to be used in two different places, showing utter disrespect for the "No Duplicate Pointers. No data should be referenced from more than one place." rule on page 26 of the [TIFF 6.0 specification](https://archive.org/details/TIFF6)), even a very long chain of IFDs does not per se violate the TIFF specification as long as it does not include circular (and thus, duplicate) references. So this error does not necessarily indicate a problem but might only be thrown because of a long, but perfectly legal, list of IFDs in a multi page TIFF file with more than 50 pages.

### Remediation
It depends. None required in case of a false alarm (long multi page TIFF without actual infinite loop), manual investigation otherwise.


## TIFF-HUL-61

### Message
> TIFF compression scheme 6 is deprecated

### Details
At least one IFD (image stream) inside the TIFF file has a [TIFF tag 259 ("Compression value")](https://web.archive.org/web/20190627040943/http://www.awaresystems.be/imaging/tiff/tifftags/compression.html) with a value of "6" ('old-style' JPEG). This is allowed in the TIFF 6.0 specification, but a [technical note published on March 17th 1995](https://alternatiff.com/resources/DftTIFF_TN2_JPEG.pdf) recommends using a new design to embed JPEG image streams into TIFF files (tag 259 = "7").

A recent version of GIMP (v. 2.10.36) appears to generate TIFFs with a thumbnail image that uses 'old-style' JPEG embedding. This may trigger TIFF-hul-61.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_61&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/nikon/d60/RAW_NIKON_D60.NEF)

### Impact
No impact was noticed so far. Though "old-style" JPEG embedding is deprecated, the technical note says that "Readers that need to handle
existing 6.0 JPEG files may read both old and new files, using whatever interpretation of the 6.0 spec they did before."

### Remediation

Needs review.

## TIFF-HUL-62

### Message
> ImageWidth not defined

### Details
TIFF 6.0 Specification, p. 17: datatype short or long, contains the number of columns in the image, i.e. the number of pixels per scanline.

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_62&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-63

### Message
> PhotometricInterpretation not defined

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_63&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-64

### Message
> ImageLength not defined

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_64&type=code)
* Examples: [1](http://www.rawsamples.ch/raws/sony/a350/RAW_SONY_A350.ARW)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-65

### Message
> Undocumented TIFF tag 

### Details
Needs review

* Type: InfoMessage
* Source location:[Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_65&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/leica/RAW_LEICA_M240.DNG)

### Impact
Needs review

### Remediation
Needs review


## TIFF-HUL-66

### Message
> \<Tag> value out of range: \<value>

### Details
The value found for the given tag is outside the range of expected values for that tag.

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_66&type=code)
* Examples: [1](https://www.rawsamples.ch/raws/samsung/RAW_SAMSUNG_NX300M.SRW)

### Impact
Needs review

### Remediation
Needs review

## TIFF-HUL-67

### Message
> File is too short

### Details
Needs Review

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_67&type=code)
* Examples: Needs Review

### Impact
Needs review

### Remediation
Needs review

## TIFF-HUL-68

### Message
> Unexpected Exception: {0}

### Details
Needs Review

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_68&type=code)
* Examples: Needs Review

### Impact
Needs review

### Remediation
Needs review

## TIFF-HUL-69

### Message
> Unexpected Exception: {0}

### Details
Needs Review

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_69&type=code)
* Examples: Needs Review

### Impact
Needs review

### Remediation
Needs review

## TIFF-HUL-70

### Message
> Embedded Exif block is too short

### Details
Needs Review

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_70&type=code)
* Examples: Needs Review

### Impact
Needs review

### Remediation
Needs review

## TIFF-HUL-71

### Message
> Bad ICCProfile in tag {0,number,#}; message {1}

### Details
Needs Review

* Type: ErrorMessage
* Source location: [Search Source](https://github.com/search?q=repo%3Aopenpreserve%2Fjhove%20TIFF_HUL_71&type=code)
* Examples: Needs Review

### Impact
Needs review

### Remediation
Needs review
