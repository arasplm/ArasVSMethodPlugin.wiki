Aras Innovator method plugin for Visual Studio support segregation methods, class properties to different file. For using this feature, you should add next string before your method, property, class defined. For example: 

![](https://user-images.githubusercontent.com/46714659/55412491-36775880-5570-11e9-87bb-fbb9e4511fc6.png)

After opening this method marked by partial string in project will be created additional item PartialFileName into directory ServerMethods-><MethodName> -> Folder1-> Folder2. 

In this file will be place partial class with method, class, property which was marked by PartialPath string. For Example:

![](https://user-images.githubusercontent.com/46714659/55412492-36775880-5570-11e9-9a63-a0142f05233d.png)