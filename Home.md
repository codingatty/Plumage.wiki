Plumage
=======

# Summary

**Plumage** is a library to obtain trademark status information from the United States Patent & Trademark Office's (PTO) [Trademark Status & Document Retrieval](http://tsdr.uspto.gov/) (TSDR) system.  It fetches XML data from the PTO's TSDR website, parses it into a set of key/value pairs via XSLT, and converts the key/value pairs into a dictionary.

Plumage is currently implemented in Python ([Plumage-py](https://github.com/codingatty/Plumage-py)), using lxml (a prerequisite) for XSLT; and in .NET, using C# ([Plumage-dotnet](https://github.com/codingatty/Plumage-dotnet)).  I plan to additionally implement it in Java.  

##Python example
````Python
from Plumage import plumage
t = plumage.TSDRReq()
t.getTSDRInfo("2564831", "r")   # get info on reg. no 2,564,831
if t.TSDRMapIsValid:
   print "Application serial no: ", t.TSDRMap["ApplicationNumber"]
   print "Trademark text: ", t.TSDRMap["MarkVerbalElementText"]
   print "Application filing date: ", t.TSDRMap["ApplicationDate"]
   print "Registration no: ", t.TSDRMap["RegistrationNumber"]
   print "Status: ", t.TSDRMap["MarkCurrentStatusExternalDescriptionText"]
   print "Owner:", t.TSDRMap["ApplicantName"]
   print "Owner address: ", t.TSDRMap["ApplicantCombinedAddress"]
````

In either case, this  will print:
````
75181334
MONTY PYTHON'S FLYING CIRCUS
1996-10-15
2564831
Registration cancelled because registrant did not file an acceptable declaratio
n under Section 8.  To view all documents in this file, click on the Trademark D
ocument Retrieval link at the top of this page.
Python (Monty) Pictures Ltd.
Room 537/538, The Linen Hall//London//W1R 5TB/GB
````
