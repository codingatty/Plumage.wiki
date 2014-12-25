Plumage by default provides the following members in the `TSDRReq` object, the most useful of which is `TSDRMap` as used in [[Basic examples]].  Some of these fields may not be set if departing from the use described at [[Basic examples]], particularly if not obtaining data in ZIP format, or if not invoking all three stages (the `getXMLData`, `getCSVData` and `getTSDRMap` method).  If invoking the stages individually, see the documentation for those methods in the section [[List of methods]] for information on which stages set which fields.

##`XMLData`

The `XMLData` field is a string containing the XML data retrieved from TSDR (directly or as encapsulated in a ZIP file).  It is the initial data obtained from the PTO.

##`CSVData`

The `CSVData` field is a string containing the key/value pairs as comma-separated values, derived from `XMLData`.  The string consists of a series of lines, each consisting of a key and its corresponding value.  The key is an alphanumeric string, and the value is a string surrounded by double-quotes.  The key and value are separated by a comma, with no spaces on the line, other than within the quote marks.  Some examples:

```CSV
RegistrationNumber,"2564831"
ApplicationNumber,"75181334"
MarkVerbalElementText,"MONTY PYTHON'S FLYING CIRCUS"
ApplicationDate,"1996-10-15"
ApplicantName,"Python (Monty) Pictures Ltd."
```

In the case of recurring fields, a given set of fields is immediately preceded by the key 'BeginRepeatedField' and immediately followed by the key 'EndRepeatedField'.  For example, each one of a series of 'MarkEvent's will appear as follows:

```CSV
BeginRepeatedField,"MarkEvent"
RawMarkEventDate,"2002-02-05-05:00"
MarkEventDate,"2002-02-05"
MarkEventDescription,"PUBLISHED FOR OPPOSITION"
MarkEventEntryNumber,"19"
EndRepeatedField,"MarkEvent"
```

The format of this data is intended to allow it to be loaded into most programs that accept comma-separated-value data, e.g. Apache OpenOffice and Microsoft Excel.  However, certain data may not be correctly parseable (for example, if a double-quote mark is included in a trademark or an applicant's name). 
