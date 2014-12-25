Plumage provides two members that provide information about any error conditions detected during processing, `ErrorCode` and `ErrorInfo`.   

`ErrorCode` is a short string containing a code indicating cause of error.  It is intended to be interrogated by the invoking program. The `ErrorCode` string begins with either "Fetch", CSV" or "Map", indicating whether the error occurred during the XML fetch stage (the `getXMLData` method), the CSV-generation stage (the `getCSVData` method), or the map-generation stage (the `getTSDRMap` method).  It may have the following values:

"Fetch-404": the requested registration or serial number was not found on TSDR.  
"CSV-NoValidXML": The key-value pair generation step was called but there was no valid XML to process.  
"CSV-ShortCSV": Key-value pairs parse to less than two pairs; usually indicates faulty XSLT.  
"CSV-InvalidKeyValuePair": An invalid key-value line was found in the CSVData; missing comma between the key and value.  
"CSV-InvalidKey": An invalid key (non-alphanumeric) was found in the CSVData.  
"CSV-InvalidValue": An invalid value (not quote-enclosed) was found in CSVData.  
"CSV-UnknownError": An unknown error occurred generating CSVData.  
"Map-NoValidCSV": The map generation step was called but there was no valid CSV data to process.

`ErrorInfo` is a longer string containing a human-readable description of the error.

The only error occurring in ordinary use is "Fetch-404", which may or may not be an error, depending on the caller's use case.  The other error codes should be encountered only if you are calling the individual stages separately, or have overridden the XSL (or the PTO modifies the format of the data it provides).


