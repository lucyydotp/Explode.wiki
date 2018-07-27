The Explode plugin system has two main purposes: *file type recognition*, and *file info columns*.
* *File type recognition* is used to, given a ```FileStream``` object, determine the file type of a file (using magic numbers and similar - inferring by the extension is not recommended)
* *File info columns* are used to, also given a ```FileStream``` object, add additional info to a file using columns in a Windows Explorer-type manner. *This hasn't been completely implemented yet and currently doesn't work!*

Both types are created by creating a class that implements ```IPluginBase``` or ```IFileTypeBase``` respectively. Both of these interfaces can be found in ```ExplodePluginBase.dll```, which is included in the Explode download.