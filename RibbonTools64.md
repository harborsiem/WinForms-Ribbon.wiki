## RibbonTools64 (64 Bit application)

**RibbonTools64** is a toolchain for designing, building and previewing your Windows Ribbon project.
This tool does support not only the .NET languages C# and Visual Basic, rather than languages like C++ and others.

Go to the Releases page of this [GitHub](https://github.com/harborsiem/WinForms-Ribbon) repository
and copy and unzip the latest version of "msi.zip" to your computer.
Install the unzipped files "RibbonFramework.msi" and "RibbonTools64.msi".
You have also to install the Microsoft Windows SDK and the Visual Studio C++ Tools.

> !Note:  
> RibbonTools64 requires 3 Microsoft tools for building the ribbon. These are the Microsoft Ribbon Compiler (UICC.exe), the Microsoft Resource Compiler (RC.exe) and the Microsoft Linker (Link.exe). The Ribbon Compiler, Resource Compiler comes with the Windows SDK. The Linker comes with Visual Studio C++ tools. The RibbonTools64 should find these tools automatically on startup. However, if it fails to do so, it will show the Settings dialog box where you can specify the location of these tools manually.

Now start the RibbonTools64 GUI application from the Windows start menu.

### RibbonTools64 Settings

In the Settings dialog you have to set Extras option flag ***Code generation for RibbonFramework***. This is the default setting.

In the Settings dialog one can set options for building the ribbon files. Also, one can set the default size
of the “RibbonTools64” Application. The settings are stored in your local AppData directory “RibbonTools64\Settings.xml”.
The paths of the Microsoft compiler and linker tools are auto detected on the first run of the tool.
When the default value of “Auto update Tools Path” is set, then the linker path is updated automatically
if necessary on every start of the RibbonTools64. Normally the user has nothing to do with this stuff.

The C# Wrapper generate a file named RibbonItems.Designer.cs and the Visual Basic Wrapper generate a file
named RibbonItems.Designer.vb. You can use one of these files for the code behind of the ribbon controls.
With optional setting switch "Wrapper class name like Markup file instead RibbonItems" one can generate
a wrapper file and class name like the markup file.

When you are using RibbonTools64 for a project written in C++ or some other languages,
then you need the *.rc or *.res files. So, you can unselect “Delete *.rc, *.res files”.
If your Ribbon application should only run on Windows 8 or later, then you can select “Allow *.png Images”
for the ribbon image files in the markup.
For C++ or some other languages, it might be useful to set another
ResourceName (Property ResourceIdentifier in the RibbonStrip class).
This is not recommended when you use the RibbonFramework.dll with C# or Visual Basic.

### RibbonTools64 from command line
You can also use the RibbonTools64 from command line, batch file, … for building the ribbon files.
The possible command parameters are listed when you call RibbonTools64 /?.

For building the ribbon files you have to call

1. RibbonTools64 path_to_markup_file --build

or

2. RibbonTools64 path_to_markup_file APPLICATION --build

APPLICATION means it is the ResourceName (ResourceIdentifier) for the generated ribbon files.
You can also use an other name. This feature you should not use with .NET WinForms.

> !Note:  
> *path_to_markup_file* means the full path of the RibbonMarkup.xml file.
