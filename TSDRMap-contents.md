This is a list of the keys reported by Plumage, and their meaning.  

**_Note: this page is very, very much under construction._**

(I hate how Github wiki does tables. This topic calls out for table treatment, but it's practically impossible to do this effectively on github wiki, so I'm still wrestling with the best way of presenting this.)

##### Table of Contents  
[Basic data](#Basic data)  
 
**Key names**. In general, Plumage uses as key names the same identifiers used as XML tags in the XML files provided by the USPTO.  Where tag names differ between ST66 and ST96 formats, the ST66 tag name is generally used.

**Repeated fields**. Generally, the value for each key is a string.  However, where a key ends with the string "List" (e.g., "MarkEventList"), the value is instead a set of entries, represented as a '''list''' (in Plumage-py) or an ```ArrayList``` (in Plumage-dotnet).  Each such entry is a ```dict``` (Plumage-py) or ```Dictionary <string, Object>``` (Plumage-dotnet).  For example, the value for key "MarkEventList" is a set of MarkEvent entries.  Each MarkEvent entry is a dictionary containing information about the event represented (for more on this example, see the MarkEvent table, below).

**Dates**.  Many dates reported in the XML files include not only the date, but an apparently arbitrary and consistent but meaningless time appended to the date.  For each such date, there is a corresponding field with the qualifier "Truncated" added to the key, to produce a value that is the date by itself.  For example, the value for key "ApplicationDate" (which appears to always have the time 5:00 AM appended to its value) may be "2009-01-12-05:00"; so the key "ApplicationDateTruncated" will have the value "2009-01-12".

**Convenience values**.  Some values, such as the truncated date values described above, are "convenience values" that do not themselves directly come from a field in the PTO-supplied XML data.  They are are based on one or more fields, and are provided for additional utility.  For example, the CorrespondentCombinedAddress keyword does not itself correspond to a single XML-based field; it combines multiple address fields to provide a single field representing an address.  The purpose of this is to provide a single field that can, for example, be examined for change from time to time to determine whether any part of the address has changed, rather than having to check each subfield individually.  If constructing an address, however, e.g., to produce a form letter, using the individual fields is preferred.  

**Diagnostic keys**. Keys beginning with "DiagnosticInfo" do not derive from the USPTO XML files. These keys are produced by Plumage as metadata for documentation and debugging purposes.

The tables below describe each of the key and the meaning of their corresponding values.  For developers, the XML tag names are identified.  In addition, the labels used in TSDR are shown.
<a name="Basic data"/>
# Basic data
| Plumage name | Description |Field name in XML files|Field name on TSDR|
| ------------- | ------------- |------------- |------------- |
| ApplicationNumber | Application serial number | ApplicationNumber&nbsp;(ST66) ApplicationNumberText&nbsp;(ST96) | US Serial Number |
| ApplicationDate | Application filing date | ApplicationDate | Application Filing Date|
| ApplicationDateTruncated| Application filing date (truncated)| |Application Filing Date |
| InternationalApplicationNumber
| PublicationDate	| Publication date | | Publication Date|
| PublicationDateTruncated| Publication date  (truncated)| | Publication Date|
| RegistrationNumber | Registration number | RegistrationNumber| US Registration Number|
| RegistrationDate| Registration date |RegistrationDate | Registration Date|
| RegistrationDateTruncated| Registration date (truncated) | RegistrationDate|Registration Date |
| RegisterCategory	
| InternationalRegistrationNumber	
| RenewalDate	
| RenewalDateTruncated	
| MarkVerbalElementText | Text of trademark | MarkVerbalElementText | Mark|
| MarkVerbalElementText	
| MarkCurrentStatusExternalDescriptionText
| MarkCurrentStatusDate	
| MarkCurrentStatusDateTruncated	


# Office Data
# Correspondent data
# Recurring data
##Applicant information
##Assignment information
##Mark Event information
#Diagnostic metadata





	




Other stuff