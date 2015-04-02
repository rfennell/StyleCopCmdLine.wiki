# PowerShell Script Usage
A PowerShell script could call the command line version of this library. However it is often easier to pass parameters as more complex variables than a command line argument allows. This project allows the direct calling of the wrapper class, thus making running StyleCop much easier.

For details of the parameters see the [command line usage](https://github.com/rfennell/StyleCopCmdLine/wiki/Command-Prompt)

    Add-Type -Path "StyleCopWrapper.dll"
    $scanner = new-object StyleCopWrapper.Wrapper
    $scanner.MaximumViolationCount = 1000
    $scanner.ShowOutput = $true
    $scanner.CacheResults = $false
    $scanner.ForceFullAnalysis = $true
    $scanner.XmlOutputFile = "$pwd\out.xml"
    $scanner.LogFile = "$pwd\log.txt"
    $scanner.SourceFiles =  @("File1.cs", "File2.cs" )
    $scanner.SettingsFile "AllSettingsEnabled.StyleCop"
    $scanner.AdditionalAddInPaths = @("C:\Program Files (x86)\StyleCop 4.7" )
    $scanner.TreatViolationsErrorsAsWarnings = $false
    $scanner.Scan()
    write-host ("Succeeded [{0}]" -f $scanner.Succeeded)
    write-host ("Violation count [{0}]" -f $scanner.ViolationCount)