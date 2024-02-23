# Using Visual Studio Code for F#
## [See YouTube Video Series - F# for Beginners](https://www.youtube.com/watch?v=yGzu0iDuMNQ&list=PLdo4fOcmZ0oUFghYOp89baYFBTGxUkC7Z&index=1&ab_channel=dotnet)

1. You need to install [.NET SDK 8.0](https://dotnet.microsoft.com/en-us/download) 
2. Then download and install [Visual Studio Code](https://code.visualstudio.com/download)
3. You may need to install [Git version control system](https://git-scm.com/download) to use Git inside Visual Stuio Code.
4. To program in F# you need to install the ionide-F# extension in Visual Studio Code.

## Creating an F# Console Project in the terminal window
1. Open the Terminal in VS-Code or the OS
2. Create or goto a folder where all your F# programs will reside. (**cd foldername**)
3. Create an empty folder for you new program (**mkdir foldername**)
4. Change into the folder (cd foldername).  The terminal prompt should look like "**C:\repos\helloworld**"
5. Enter "**dotnet new console -lang F#**"
6. To run the program enter "**dotnet run**"
7. Before using Git version control add this [.gitignore file to you project folder](https://github.com/BNU-Comp/FSharp/blob/main/.gitignore).
