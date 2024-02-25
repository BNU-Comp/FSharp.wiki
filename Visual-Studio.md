# Short Guide to Visual Studio 2022
![VS 2022 17.01](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/2022-01-23_20-39-07.png)

## Download Visual Studio 2022

For use at home you can download and install the Community edition of Visual Studio 2022 for free on Windows only.
It is no longer available on the mac.  Users of the mac will now have to use Visual Studio Code or some other IDE.

[Downloading Visual Studio for Windows](https://visualstudio.microsoft.com/downloads/)   
  
Alternatively you can go to [BucksAnywhere](https://bucksanywhere.bucks.ac.uk/login) and use Visual Studio 2022 Enterprise edition.  This does not install the software in the usual way.  It uses Microsoft's [System Centre Configuration Manager (SCCM) ](https://docs.microsoft.com/en-us/mem/configmgr/core/understand/introduction) which has been available since 2012 and requires the installation of an AppsAnywhere client.

## VS F# Console Project
This is difficult to find in the Create New F# Project dialog without selecting all three categories, language, os and project type.
![F# Console Project](https://github.com/BNU-Comp/FSharp/blob/main/images/fsharp_solution.jpg)

## Git Experience in Visual Studio 

As of version 16.8.3 Visual Studio is now the default experience and there is a Git menu in the main menu bar.

[This is summarised in this 5 minute video](https://youtu.be/UHrAg3iKoe0)    

[More details can be found in this Microsoft Documentation](https://docs.microsoft.com/en-us/visualstudio/ide/git-with-visual-studio?view=vs-2019)

1. Goto Git Changes window and click on Create Git Repository
2. After every code change click on **Commit & Push** to save changes.

![Git Changes](https://github.com/BNU-Comp/FSharp/blob/main/images/createGit.jpg)

## Adding New Source Files for F#
1. Click on the project name in the solution explorer and select **Add New Item**
2. In the New Items dialog select **Source File F#" and give it a name


## History of Visual Studio

[History of Microsoft Development Languages](https://youtu.be/wI3vJDQnBWI)
![Visual Studio History](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/VS%20History.jpg)    

This is a short video (15 mins) produced in 2020 plotting the history of language development by Microsoft from the early days of BASIC (1975) to C# today (2021).
## Visual Studio Code
Visual Studio Code is a very different product, although the name is similar.  It is a lightweight version of Visual Studio and lacks many of the advanced features.  However it has proved very popular as a multiplatform tools for developing a wide range of languages, and its development over the last 10 years has been interesting.  It could be used for console App development or ASP.NET Core development, but it cannot handle multiple projects as their is no concept of a solution containing projects.  It is fundamentally based on folders containing files with Git built in.
[The Development of Visual Studio Code]()    

You can use Visual Studio Code instead of Visual Studio as it is much smaller and will run much quicker on low performance computers.  It does require the use of the command prompt though.
[How to use Visual Studio Code for C# Console Applications](https://docs.microsoft.com/en-us/dotnet/core/tutorials/with-visual-studio-code)
 