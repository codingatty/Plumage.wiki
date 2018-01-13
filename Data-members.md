The TSDRReq contains a number of members, which are populated after a call to one or more methods (usually the `getTSDRInfo` method). The most useful of these is the `TSDRData` object, which contains status information for the trademark application that was the subject of the `getTSDRInfo`. Other data members give access to additional data, such as trademark images, the PTO-supplied zip and XML files, and other data as documented below. Some of these members may not be set if you use methods other than `getTSDRInfo` (i.e. using only a subset of the `getXMLData`, `getCSVData` and `getTSDRMap` methods), or if the ZIP format is not used (for example, images are provided only in the ZIP files). If invoking the stages individually, see the documentation for those methods in the section [[Methods]] for information on which stages set which members.

# The `TSDRData` object
The `TSDRData` object is usually the only object that will be referenced. It contains the following members:

## `TSDRMapIsValid`
`TSDRMapIsValid` is a boolean value that indicates whether the status data in `TSDRSingle` and `TSDRMulti` have been set.

## `TSDRSingle`

## `TSDRMulti`


Plumage by default provides the following members in the `TSDRReq` object, the most useful of which is `TSDRMap`, as shown in [[Basic examples]].  
For most applications, the only member that will be used is `TSDRMap`.

##`TSDRMap`
`TSDRMap` is a mapping of the TSDR data provided by the PTO, derived from `CSVData`.  For most applications, this is likely the only member that will be used.

`TSDRMap` keys typically correspond to the attribute names in the XML data provided by TSDR (which may vary from the labels displayed on TSDR itself).  Values are either strings, for non-recurring data (such as  application number, registration date, etc.); or lists, for recurring (or potentially recurring) data (such as events in the application prosecution history, ownership at various stages of prosecution, or assignments of the application).

In Plumage-py, `TSDRMap` is implemented as a dictionary.  Non-recurring data is represented as a ``string``.  Recurring data is represented as a Python ``list``.  Each entry in the list is a dictionary whose keys and data are each strings. 

In Plumage-dotnet (C#), `TSDRMap`  is implemented as type `Dictionary<string, Object>`.  Non-recurring data is
a  ``string``, but stored as ``Object`` (because TSDRMap values may be either strings of non-recurring data or lists of recurring data).   Recurring data is represented as type ``ArrayList``.  Each entry in the ``ArrayList`` is of type ``Dictionary<string, Object>``, whose keys and data are each ``string``s.

Entries for recurring and non-recurring data can be distinguished by key name. All keys for recurring data end in the characters "List" (e.g., ``MarkEventList``, ``ApplicantList``, ``AssignmentList``). No keys for non-recurring data end in "List".

If this explanation sounds a little obtuse, take a look at the [[Basic examples]]; in practice it's pretty straightforward.

A complete list of elements returned in ``TSDRMap`` can be found in [[TSDRMap contents]].

##`XMLData`
The `XMLData` member is a string containing the XML data retrieved from TSDR (directly or as encapsulated in a ZIP file).  It is the initial data obtained from the PTO.

##`CSVData`
The `CSVData` member is a string containing the key/value pairs as comma-separated values, derived from `XMLData`.  The string consists of a series of lines, each consisting of a key and its corresponding value.  The key is an alphanumeric string, and the value is a string surrounded by double-quotes.  The key and value are separated by a comma, with no spaces on the line, other than within the quote marks.  Some examples:

```CSV
RegistrationNumber,"2564831"
ApplicationNumber,"75181334"
MarkVerbalElementText,"MONTY PYTHON'S FLYING CIRCUS"
ApplicationDate,"1996-10-15"
ApplicantName,"Python (Monty) Pictures Ltd."
```

In the case of recurring fields, a given set of fields is immediately preceded by the key 'BeginRepeatedField' and immediately followed by the key 'EndRepeatedField'.  For example, each one of a series of `MarkEvent`s will appear as follows:

```CSV
BeginRepeatedField,"MarkEvent"
RawMarkEventDate,"2002-02-05-05:00"
MarkEventDate,"2002-02-05"
MarkEventDescription,"PUBLISHED FOR OPPOSITION"
MarkEventEntryNumber,"19"
EndRepeatedField,"MarkEvent"
```

The format of this data is intended to allow it to be loaded into most programs that accept comma-separated-value data, e.g. Apache OpenOffice and Microsoft Excel.  (Note: there might be some rare cases where the data supplied by the PTO contains some characters that would prevent it from being parsed as valid CSV data; for example, if a double-quote mark is included in a trademark or an applicant's name. I'm not expecting this CSV-export feature to be much used, so haven't tried to bullet-proof it against all data. If this is an area that turns out to actually get use, I'll revisit this.) 

##`ZipData`
The `ZipData` field is a binary string containing the zip file retrieved from the PTO.   If written to a local file (e.g. "foo.zip"), the resulting file can be used like any standard ZIP file.

This field is set only if data was requested from TSDR in ZIP format (the default); otherwise it is set to `None` (Plumage-py) or `null` (Plumage-dotnet).

##Image data fields (`ImageThumb`, `ImageFull`)
Two members provide image data provided by TSDR.  These fields are set only if data was requested from TSDR in ZIP format (the default), and the ZIP data includes the applicable image data; otherwise they are set to `None` (Plumage-py) or `null` (Plumage-dotnet).

The `ImageThumb` member contains binary data for a thumbnail image of the mark, if provided by PTO. This field corresponds to the ZIP file member `markThumbnailImage.jpg`, a JPEG file.

The `ImageFull` member contains binary data for a larger image of the mark, if provided by PTO. This field corresponds to the ZIP file member `markImage.jpg`.  Despite the `.jpg` suffix, this has been found to be a PNG-format file.

_Note (2015-09-01): I have recently discovered that ZIP files provided by TSDR no longer include valid image files; at least not consistently.  Specifically, `markImage.jpg` is no longer included in the file, and `markThumbnailImage.jpg` is now an empty (zero-length) file.  Plumage will faithfully provide the zero-length thumbnail file to the user.  Callers should confirm that the image member (either `ImageThumb` or `ImageFull`) is both present and non-zero length before using it.  I have reported the issue to the PTO's TSDR team._

##Data validity flags (`XMLDataIsValid`, `CSVDataIsValid`, `TSDRMapIsValid`)
A set of boolean members are provided to indicate whether the corresponding data member contains valid data.  The fields  `XMLDataIsValid`, `CSVDataIsValid`, and `TSDRMapIsValid`  respectively indicate whether the members `XMLData`, `CSVData`, and `TSDRMap` contain usable data.


##Error information (`ErrorCode`, `ErrorInfo`)
Two members provide information about any error conditions detected during processing.   `ErrorCode` is a short string containing a code indicating cause of error.  It is intended to be interrogated by the invoking program.  `ErrorInfo` is a longer string containing a human-readable description of the error.

`ErrorCode` and `ErrorInfo` are more fully discussed in [[Errors and exceptions]].