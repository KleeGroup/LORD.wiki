This mode helps creating a configuration file. Default filename is "ConfigNew.xml" and must be renamed to "config.xml" in order to be taken into account by client mode.

Before anything you'll want to define data-files options (common values for all files) : 
* encoding : which encoding is expected
* field separator
* decimal separator (thousands separator is not expected)

![File options](https://github.com/KleeGroup/LORD/blob/master/doc/images/LORD-Admin-Options.png)

Left panel shows a list of data-files sorted by categories. Categories are logical sets of files. This differs from group number which defines a processing order (in layer, see below). Categories and Group number can however match each other with base categories like "Reference" or "User" that may more or less be independent from business data.

You may duplicate a file definition which is a time saving way to create almost similar files (from multiple sources, being similar due to extraction process), or splitted data.

![Admin window](https://github.com/KleeGroup/LORD/blob/master/doc/images/LORD-Admin-Main.png)
