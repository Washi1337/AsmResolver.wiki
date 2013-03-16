## The Win32Assembly class

The Win32Assembly class is the main class that you are going to use when you are using AsmResolver. From here, you read and write applications, access properties, headers and execute functions.


## Reading an Assembly
To load an application in AsmResolver with C#, you can use the following snippet:

`Win32Assembly assembly = Win32Assembly.LoadFile("C:\YourAssembly.exe");`


### Reading Parameters

There are some reading parameters that can be specified. These parameters are being represented by the **ReadingParameters** class, containing all the options you can use.

Usage

` ReadingParameters parameters = new ReadingParameters(); `

There are several options you can change.

* **IgnoreDataDirectoryAmount**.  
This option indicates whenever the assembly should be read by using the default amount of Data Directories, which is 16.
* **OnlyManaged**.  
This option indicates whenever only the vital PE headers and the .NET Data Directory should be processed. This may reduce loading time when opening .NET applications.

You can use these parameters by specifying it in the second parameter of the LoadFile method.

` Win32Assembly assembly = Win32Assembly.LoadFile("C:\YourAssembly.exe", parameters); `
</code>


## Writing an Assembly

### The QuickSave Method

The QuickSave method writes the assembly file to the destination file or stream. This method is the quickest way of saving an assembly. Therefore it's only useful when making changes that don't affect the structure of the program. If you add or remove members, such as sections or resources, it is required to rebuild the application since all offsets have to be recalculated again.

Usage of the QuickSave method:

`assembly.QuickSave("C:\OutputFile.exe");`

or

`assembly.QuickSave(outputStream);`

### The Rebuild Method

The Rebuild method rebuilds the assembly and writes it to the destination file or stream. This method allows you to add or remove certain items, such as sections or resources. The rebuilder will recalculate every offset and size and reconstruct the entire PE file. 

*NOTE: The rebuilder is not finished and therefore it might cause errors*

Usage

`assembly.Rebuild("C:\OutputFile.exe", parameters);`

or

`assembly.Rebuild(outputStream, parameters);`

### Writing Parameters

The Rebuild method needs special parameters to rebuild the application. The **WritingParameters** class represents these parameters. This class consists of the following properties:

* **RebuildResources**  
Indicates whenever the PE writer should rebuild the resources directory.
* **RebuildExportTable**  
Indicates whenever the PE writer should rebuild the exports table.
* **RebuildImportTable**  
Indicates whenever the PE writer should rebuild the imports table.
* **RebuildNETHeaders**  
Indicates whenever the PE writer should rebuild the .net headers and tables.
* **BuildAsManagedApp**  
Indicates whenever the PE writer should rebuild the application as a .NET compiler would do.

Usage

`WritingParameters parameters = new WritingParameters();`
