

# StyleCopCmdLine
StyleCopCmdLine is wrapper project to make it possible to easily call StyleCop from a command prompt or a PowerShell script. It has been built against a variety of versions of StyleCop including [StyleCop 4.7](http://stylecop.codeplex.com/). The last release is against [StyleCop 5.0](https://www.nuget.org/packages/StyleCop/)

The initial design plan had been to do all the work in PowerShell but it was far easier to do the async event handling in C# and just provide a wrapper class to allow consumption from anything that can use a .NET library.

The core C# code is taken from the ALM Rangers TFS custom build activities project, with the Windows Workflow logic removed. See https://github.com/tfsbuildextensions/CustomActivities for the original project.

## Usage
* This project can be used from a [Command Prompt](Command-Prompt)
* Or using a [PowerShell script](PowerShell-script)

## Solution Structure
The solution is made of the following projects
* StyleCopWrapper - The main code, based on the TFS build activity 
* StyleCopWrapper.Tests - Unit tests 
* StyleCopCmdLine - The entry point EXE project, this is a separate project to the main code to allow the DLL to be loadable from a PowerShell script
* MyCustomRules - A sample StyleCop custom rule DLL used in unit testing
* PowerShellWrapper - A sample PowerShell script
