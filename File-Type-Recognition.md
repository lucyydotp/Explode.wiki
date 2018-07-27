File type recognition is created by implementing ```IFileTypeBase```, which consists of two required methods: ```string CheckFileType(FileStream)``` and ```int ExecuteFile(FileStream)```. ```CheckFileType``` is used to check if a certain file is the type declared by your plugin. 

```CheckFileType``` should be implemented in the following way:
* Use the FileStream to check the file type (avoid using file extensions if possible)
* If the file types matches your type, then return *a user-friendly type name* (e.g. "Text Document")
* If it doesn't, then *return null*

```ExecuteFile``` should be implemented in the following way:
* If these files have to be executed in a specific way, then execute the file in that way, then *return 1*
* If not, then *return 0*, and the OS will execute the file in its default way

Here's an example in C#:
```c#
using ExplodePluginBase;
using System.IO;
namespace ExampleFileType {
    public class ExampleFileType : IFileTypeBase 
    {
        public string CheckFileType(FileStream s) 
        {
            if (new string(s.Read(4)) == "ABCD") 
            {
                return "Example File";
            }
            return null;
        }
        public int ExecuteFile(FileStream s) {
            return 0;   
```