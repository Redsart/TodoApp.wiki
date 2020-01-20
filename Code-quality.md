I chose to use Microsoft.CodeAnalysis.FxCopAnalyzers package because it consists Microsoft recommended code quality rules and .NET API usage rules, including the most important FxCop rules, implemented as analyzers using the .NET Compiler Platform (Roslyn).
These analyzers check your code for security, performance, and design issues, among others. The documentation for FxCop analyzers can be found at https://docs.microsoft.com/en-gb/visualstudio/code-quality/fxcop-analyzers?view=vs-2019.
I am using "Microsoft All Rules" set of rules, if you want to change it, go to Project name -> Properties -> Code Analysis, mark "Enable Code Analysys on Build" if it desn't marked, then choose from the dropdown menu "Run this rule set" youre prefered rules set.

### Instalation:
For instalation, just follow Microsoft instruction's at https://docs.microsoft.com/en-gb/visualstudio/code-quality/install-fxcop-analyzers?view=vs-2019.

### How to run the analyzer: