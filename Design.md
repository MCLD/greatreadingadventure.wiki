**Note this design information reflects [code under development in the v2.3 pull request](/MCLD/greatreadingadventure/pull/27) which has not been merged into this tree yet.**

### Back-end software

* [ASP.NET Web Forms](http://www.asp.net/web-forms) backed by [C#](https://msdn.microsoft.com/en-us/vstudio/hh341490.aspx) [code-behind](https://support.microsoft.com/en-us/kb/303247)
* [ASP.NET User Controls](https://msdn.microsoft.com/en-us/library/y6wb1a0e.aspx)

The use of ASP.NET Web Forms and User Controls allows some amount of customization without needing to recompile the software. ASCX (User Control) and ASPX (Web Form) files can be edited to provide additional pages or to modify the layout.

Some **[[ASP.NET Conventions]]** are used in the GRA.

### Front-end user interface

* [Bootstrap](http://getbootstrap.com/) - **[[Bootstrap conventions]]** used in the GRA.
* [jQuery](https://jquery.com/)