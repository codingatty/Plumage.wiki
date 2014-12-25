##`TSDRReq`
To use Plumage, first create a `TSDRReq` object as follows.

Plumage-py:
```Python  
t = plumage.TSDRReq()
```
Plumage-dotnet (C#; see [[Basic examples]] for other .NET languages):
```C#
Plumage.TSDRReq t = new Plumage.TSDRReq();
```

The resulting `TSDRReq` object can then be used to obtain data from the PTO; and to indicate how it is to be processed.  

In the following examples, it is assumed that `t` is a `TSDRReq` object.  The phrase "`None`/`null`" refers to `None` in Plumage-py and `null` in Plumage-dotnet.

##`getTSDRInfo`
`t.getTSDRInfo`(_identifier_[, _tmtype_])  
Obtain TSDR information for the identifier _identifier_ (string), which is interpreted depending on the value for _tmtype_ (string).  

If _tmtype_ is "s", _identifier_ must be an 8-digit application serial number.  If _tmtype_ is "r", _identifier_ must be an 7-digit registration number.  

If _tmtype_ is omitted (or `None`/`null`), _identifier_ is the pathname of a local file.  This form is normally used only for testing.

`getTSDRInfo` is the standard way of using Plumage, and is the equivalent of successive calls to the `getXMLData`, `getCSVData` and `getTSDRMap` methods.  It sets each of the members listed in the descriptions for those methods.  You may wish to call the methods individually, for example, if you only need the result from a particular method (i.e., just the XML or CSV data).  It may also be done if you are providing your own data rather than fetching from the PTO, or modifying data from the PTO between steps.  In this case be aware that additional errors may result; see [[Errors and exceptions]].

##`getXMLData`
`t.getXMLData`(_identifier_[, _tmtype_])  
Obtain raw TSDR data for the identifier _identifier_ (string), which is interpreted depending on the value for _tmtype_ (string).  The data obtained depends on the value set by the `setPTOFormat` method and includes at least the XML data `t.XMLData`.  If the data is in ZIP format, `t.ZipData` is set, and image data (`t.ImageThumb` and `t.ImageFull`) is set if the ZIP file contains image data.

If _tmtype_ is "s", _identifier_ must be an 8-digit application serial number.  If _tmtype_ is "r", _identifier_ must be an 7-digit registration number.  If _tmtype_ is omitted (or `None`/`null`), _identifier_ is the pathname of a local file.  This form is normally used only for testing.

Members set:  
* `t.XMLData`
* `t.ZipData` (optional)
* `self.ImageThumb` (optional)
* `self.ImageFull` (optional)



##`getXMLDataFromFile`
##`getXMLDataFromPTO`
##`getCSVData`
##`getTSDRMap`
##`reset`
##`setXSLT`
##`unsetXSLT`
##`setPTOFormat`
##`unsetPTOFormat`
##`resetXMLData`
##`resetCSVData`
##`resetTSDRMap`
