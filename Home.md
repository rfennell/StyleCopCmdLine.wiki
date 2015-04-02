

# StyleCopCmdLine
StyleCopCmdLine is wrapper project to make it possible to easily call StyleCop from a command prompt or a PowerShell script. It has been built again [StyleCop 4.7](http://stylecop.codeplex.com/)

The initial plan had been to do all the work in PowerShell but it was far easier to do the async event handling in C# and just provide a wrapper class.

The core C# code is taken from the ALM Rangers TFS custom build activities project, with the Windows Workflow logic removed. See https://github.com/tfsbuildextensions/CustomActivities for the original project.

## Usage
* This project can be used from a [command prompt](Command Prompt)
* Or using a [PowerShell script](PowerShell script)


