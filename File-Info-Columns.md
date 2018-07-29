File info columns are created by implementing ```IPluginBase```, which consists of the method: ```string ColumnData(FileStream)``` and the property ```string FriendlyName```. ```ColumnData``` is used to get the data to be shown for a particular file, and ```FriendlyName``` contains the header text for your column.

Here's an example in C#:
```c#
using ExplodePluginBase;
using System.IO;
namespace ExampleFileType {
    public class ExampleColumn : IPluginBase 
    {
        public string FriendlyName
        {
            get { return "Name"; } // this is your column header
        }
        public string ColumnData(FileStream s) 
        {
            return s.Name; // put whatever you like here - this just returns the full path of the file
        }
    }
}
```