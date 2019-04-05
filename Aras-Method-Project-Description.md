Created project has next structure: 

![Project structure](https://user-images.githubusercontent.com/46714659/55628751-310d4e80-57ba-11e9-9952-d602c42d63fe.png)


**Figure 1. Project structure**

| Item name   | Item Description |
| ------------- | ------------- |
| ArasLibs | This folder contains all dll for current service pack which needed for creating methods |
| Attributes | Folder to store ArasVSMethod plugin attributes |
| ExternalPathAttribute.cs | This file used for segregating external method code to difference files |
| PartialPathAttribute.cs | This file used for segregating method code to difference files |
| DefaultCodeTemplates | This folder contains xml files with default code which will be inserted into created method code for selected template and event data. |
| Rulesets | This folder contains Aras code analysis rule set |
| ServerMethods | This folder will contain all created/opened method files |
| GlobalSuppressions | Uses for suppressing code analysis rules |
| method-config.xml | This file contains code for methods templates. |
| packages.config | This file contains configuration for NuGet packages which used in current project |
| projectConfig.xml | This file contains information about connection methods |

**Table 1: Description of Aras Innovator VS method plugin template**