# Requirements
## Plumage-py
[Plumage-py](https://github.com/codingatty/Plumage-py) requires Python 2.  It was coded using Python 2.7.5; however, earlier or later releases of Python 2 will probably also work.  

For XML support, Plumage-py uses the `lxml` Python module, which must be installed prior to using Plumage-py.  Plumage was developed and tested with lxml V3.2.3, although I expect that most earlier releases (any release supporting XSLT) will also work.  `lxml` is available at http://lxml.de/.   Although the lxml web site includes instructions for building from source, most Windows users will prefer to use the unofficial Windows binaries at http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml . 

## Plumage-dotnet
[Plumage-dotnet](https://github.com/codingatty/Plumage-dotnet) requires the the Microsoft .NET Framework 4.5.3 or later.  4.5.3 was the first release of the .NET framework to support the ZIP file format in which the PTO delivers its TSDR data.  The current release of the .NET framework is available at http://www.microsoft.com/net .

# Installation
## Plumage-py
To install Plumage-py:

1. Download and install `lxml` (see "Requirements", above) if not already installed.

2. Download the Plumage-py code. For convenience, you can download a `.zip` or `.gz` file of the most current release from the [Plumage-py releases page](https://github.com/codingatty/Plumage-py/releases). 

3. Create a directory named `Plumage` in your PYTHONPATH.  For testing purposes, you may wish to create the directory as a subdirectory in the same location as your test application.  For general use, you will probably want to place it in the `Libs` / `site-packages` directory.

4. Copy the following files to the `Plumage` directory:

    * `__init__.py`
    * `plumage.py`
    * `ST66.xsl`
    * `ST96.xsl`
 
## Plumage-dotnet
To install Plumage-dotnet from source:

1. In Visual Studio, create a **Library** project named `Plumage`.
2. Add the files `TSDRReq.cs`, `ST66.xsl` and `ST96.xsl`.
3. In Visual Studio, open `TSDRReq.cs` and add the files `ST66.xsl` and `ST96.xsl` as resources; save.
4. Compile.

Use the resulting DLL as you would any other.

If you do not wish to compile from source, you can download a `.dll` file of the most current release from the [Plumage-dotnet releases page](https://github.com/codingatty/Plumage-dotnet/releases). The DLLs posted there include the release number (e.g., `Plumage-1.2.0.dll`); rename to `Plumage.dll`.