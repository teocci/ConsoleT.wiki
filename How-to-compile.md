You can get freely [Visual Studio 2015 Community](http://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx).

_ATL/MFC was missing from **Visual Studio Express**.
But Visual Studio Community and Visual Studio Professional share the same features.
You must check the optional feature `Microsoft Foundation Classes for C++` during **Visual Studio Community** installation._

You also need [boost](http://www.boost.org/).

To configure boost include path (in *Console* and *ConsoleHook* projects) , you can see files named *BoostIncludePath.props.user.template*, the usage is described inside.

**To build localized DLLs**, you need
- iconv.exe ([GNU tools](https://mlocati.github.io/gettext-iconv-windows/)).

And finally, **to build the help file**, you need
- [HTML Help Workshop and Documentation](http://www.microsoft.com/en-us/download/details.aspx?id=21138),
- [pandoc](https://github.com/jgm/pandoc/releases/),
- and csplit.exe ([GNU tools](http://unxutils.sourceforge.net/)).
