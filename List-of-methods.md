##`TSDRReq`
To use Plumage, first create a `TSDRReq` object as follows.

Python:
```Python  
t = plumage.TSDRReq()
```
C# (see [[Basic examples]] for other .NET languages)
```C#
Plumage.TSDRReq t = new Plumage.TSDRReq();
```

The resulting `TSDRReq` object can then be used to specify what data is to be obtained from the PTO an to cause it to be obtained.  In the following examples, it is assumed that `t` is a `TSDRReq` object.

##`getTSDRInfo`
`t.getTSDRInfo`(_identifier_[, _tmtype_])

Obtain TSDR information for the identifier _identifier_ (string), which is interpreted depending on the value for _tmtype_ (string).  

If _tmtype_ is "s", _identifier_ must be an 8-digit application serial number.  If _tmtype_ is "r", _identifier_ must be an 7-digit registration number.  

If _tmtype_ is omitted or None (Plumage-py) or null (Plumage-dotnet), _identifier_ is the pathname of a local file.  This form is normally used only for testing.

`getTSDRInfo` is the equivalent of successively calling `getXMLData`, `getCSVData` and `getTSDRMap`.


##`getXMLData`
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
