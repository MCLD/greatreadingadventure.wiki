## Environment

GRA code should successfully compile using the free [Visual Studio Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) edition. External dependencies are managed with NuGet and should be automatically downloaded upon the first build.

By default, GRA is configured to use LocalDB as a database for development and testing. While not packaged with Visual Studio Community, it can easily be added by selecting the notification flag in the title bar of Visual Studio and choosing to install the "MS SQL Server Update for database tooling". Alternately, the [SQL Server Data Tools (SSDT)](https://msdn.microsoft.com/en-us/library/mt204009.aspx) package can be installed manually by downloading it from Microsoft.

If you have any trouble getting the package to build, please submit an [issue](https://github.com/MCLD/greatreadingadventure/issues/new) with details.

### Running locally

Once the solution has built, you can run the SRP project in order to get the initial setup screen in a browser. If you don't change the default database settings during configuration (you may need to enter text for the database user names and logins so that you can complete the configuration but they won't be saved or used in a LocalDB configuration), the software should deploy to a LocalDB named `SRP` under the `(localdb)\ProjectsV12` instance (you can see this by selecting *SQL Server Object Explorer* from the *View* menu.

### Design/Architecture

For software design and architectural hints, see the [[Design]] wiki page.

## Manual

See the [[Manual]] wiki page for details on contributing to the manual.

## Test

Please review the current [Test Plan](Test-Plan).

## Release

In order to prepare a release, please review the [Release Engineering](Release-Engineering) Wiki article.