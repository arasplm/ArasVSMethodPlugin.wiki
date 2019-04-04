DefaultCodeTempaltes folder contains files with code which will be inserted into crated method code, unit test and wrapper class. 

Default code template file has next structure: 

![](https://user-images.githubusercontent.com/46714659/55412058-6a05b300-556f-11e9-96d8-bdc15f7e0b0c.png)

| Item name | Item Description |
| ------------- | :------------ |
| templateName  | This attribute contains template name which used for creating method |
| eventData | This attribute contains event data which used for creating method |
| wrapper_code | This node contains code which will be included to wrapper code instead $(MethodCode) tag in selected template code |
| simple_code | Contains code which will be inserted info method file and unit tests file  |
| source_code | This node contains code for inserting into method file |
| test_code  | This node contains code for inserting into unit test file |

**Table 1: Default code template description**