I chose to use Microsoft.CodeAnalysis.FxCopAnalyzers package because it consists Microsoft recommended code quality rules and .NET API usage rules, including the most important FxCop rules, implemented as analyzers using the .NET Compiler Platform (Roslyn).
These analyzers check your code for security, performance, and design issues, among others. The documentation for FxCop analyzers can be found at https://docs.microsoft.com/en-gb/visualstudio/code-quality/fxcop-analyzers?view=vs-2019.
I am using "Microsoft All Rules" set of rules, if you want to change it, go to Project name -> Properties -> Code Analysis, and then choose from the dropdown menu "Active rules:" (for VS2019) youre prefered rules set. You will see a Description for the chosen set of rules under the dropdown menu.

### Instalation:
For instalation, just follow Microsoft instruction's at https://docs.microsoft.com/en-gb/visualstudio/code-quality/install-fxcop-analyzers?view=vs-2019.

### How to run the analyzer:
To run the analyzer, go to Project name -> Properties -> Code Analysis and mark "Run on build" option, then go to solution explorer and pres "Build".

### Where to see the warinings/errors:
After you build youre project, look at the error window the warnings/errors in youre code will be there.