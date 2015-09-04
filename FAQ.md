##### Table of Contents  
[1. Why "Plumage"?](#1. Why "Plumage"?)
<br>
[2. Why can't I retrieve by international registration number?](#2. Why can't I retrieve by international registration number?)
<br>
[3. Why can't I retrieve by U.S. reference number?](#3. Why can't I retrieve by U.S. reference number?)

#1. Why "Plumage"?
The [Oppedahl Patent Law Firm](http://www.oppedahl.com/) makes available for free a wonderful tool, called "[Feathers](http://www.oppedahl.com/feathers/)", for tracking trademark data through the USPTO's former [Trademark Application and Registration Retrieval](http://www.uspto.gov/trademarks/notices/old_TARR.jsp] (TARR) site.  (Get it?  TARR and Feathers?)  The US PTO has retired TARR itself in favor of the new [Trademark Status and Document Retrieval](https://tsdr.uspto.gov/) (TSDR) system that Plumage accesses.  

For now, the PTO continues to maintain the TARR interface itself to access TSDR (primarily, I think, because so many of its clients depend on Feathers), but its days are probably numbered.  I wrote Plumage in order to facilitate porting Feathers to use TSDR.  The name "Plumage" is an homage to Feathers, with Carl Oppedahl's blessing.

#2. Why can't I retrieve by international registration number?

Some Feathers users may note that Feathers allows tracking by international registration (IR) number, and Plumage does not.

I looked into this, and determined that there's no dependable way to track an application through TSDR by IR number, primarily because there is no one-to-one mapping between an IR number and a single corresponding application.  Consider, for example, [IR no. 0836006](http://tsdr.uspto.gov/#caseNumber=0836006&caseType=INTL_REGISTRATION_NO&searchType=statusSearch).  This international registration corresponds to seven different U.S. applications and registrations: 

* Ser. no. [72/176,613](http://tsdr.uspto.gov/#caseNumber=72176613&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 791,851;
* Ser. no. [72/176,614](http://tsdr.uspto.gov/#caseNumber=72176614&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 773,006;
* Ser. no. [72/176,615](http://tsdr.uspto.gov/#caseNumber=72176615&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 791,952;
* Ser. no. [72/176,772](http://tsdr.uspto.gov/#caseNumber=72176772&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 773,318;
* Ser. no. [78/367,491](http://tsdr.uspto.gov/#caseNumber=78367491&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 3,064,375;
* Ser. no. [78/367,492](http://tsdr.uspto.gov/#caseNumber=78367492&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 3,121,530; and
* Ser. no. [78/367,495](http://tsdr.uspto.gov/#caseNumber=78367495&caseType=SERIAL_NO&searchType=statusSearch), reg. no. 3,064,376.

All of these applications and registrations are equally representative of IR no. 0836006 and each has an equal claim to being ''the'' application/registration represented by it.  But each has a completely different set of TSDR status data.  As a design decision, I decided that, rather than select one application over all the rest, I would simply not support search by IR number at this time.  I figure the typical user wishing to track a particular application will enter the IR number into TSDR directly to get the application number, which could then be used with Plumage.

I considered, and am still considering, adding a "helper method" that would provide an IR-based API.  I could allow Plumage to accept an IR number, and return a list of application numbers, and the calling program could then interrogate each of those applications.  In the interest of producing a working API, though, I decided to shelve that for now, and maybe add it as an additional feature in the future.  If his is something that interests you, please let me know.

#3. Why can't I retrieve by U.S. reference number?

TSDR allows a user to retrieve application status by U.S. reference number.  Plumage does not support this for two reasons.

First, my initial goal was to support the same access that Feathers does.  Feathers does not support lookup by U.S. reference number, so I didn't see a need to, either.

Second, lookup by U.S. reference number introduces the same ambiguity that lookup by international registration numbers, as discussed in question #2 above.  For example, U.S. reference number [Z1231384](http://tsdr.uspto.gov/#caseNumber=Z1231384&caseType=US_REFERENCE_NO&searchType=statusSearch) correponds to the same seven applications as [IR no. 0836006](http://tsdr.uspto.gov/#caseNumber=0836006&caseType=INTL_REGISTRATION_NO&searchType=statusSearch).

As with IR numbers, I could always add a helper app that could return a list of application numbers, ifthat would be useful.


