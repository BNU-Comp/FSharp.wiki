# Using Visual Studio Code for F#
## [See YouTube Video Series - F# for Beginners](https://www.youtube.com/watch?v=yGzu0iDuMNQ&list=PLdo4fOcmZ0oUFghYOp89baYFBTGxUkC7Z&index=1&ab_channel=dotnet)

1. You need to install [.NET SDK 8.0](https://dotnet.microsoft.com/en-us/download) 
2. Then download and install [Visual Studio Code](https://code.visualstudio.com/download)
3. You may need to install [Git version control system](https://git-scm.com/download) to use Git inside Visual Studio Code.
4. To program in F# you need to install the Ionide-F# extension in Visual Studio Code.

![F# Inonide](https://github.com/BNU-Comp/FSharp/blob/main/images/fs-Ionide.jpg)

## Creating an F# Console Project in the terminal window
1. Open the Terminal in VS-Code or the OS
2. Create or goto a folder where all your F# programs will reside. (**cd foldername**)
3. Create an empty folder for you new program (**mkdir foldername**)
4. Change into the folder (cd foldername).  The terminal prompt should look like "**C:\repos\helloworld**"
5. Goto File -> Open Folder and open the folder.
6. Enter "**dotnet new console -lang F#**"
7. To run the program enter "**dotnet run**"

![Running F#](https://github.com/BNU-Comp/FSharp/blob/main/images/fs-dotnet%20run.jpg)

# Using Git & GitHub Source Control
1. If Git is not already installed on your computer than install it [Git Downloads](https://git-scm.com/downloads)
2. Before using Git version control add this [new text file called "**.gitignore**" to your project folder](https://github.com/BNU-Comp/FSharp/blob/main/.gitignore).
3. .gitignore lists all the types of files that do not need to be under sources control.
4. Goto Source Control in VS Code and Initialise a Git repository.  Commit the changes locally.
5. Publish your local repository to an empty GitHub repository.  It needs to be public for tutors to access.
 
# Using GitHub Copilot
GitHub Copilot can be added as an extension to VS Code.  You need to sign up as a student on GitHub to get free access to GitHub Copilot.

![Copilot](https://github.com/BNU-Comp/FSharp/blob/main/images/copilot.jpg)

# Running F# Interactively with VS-Code
There are several ways that F# can be executed interactively using VS-Code.  
1. In the terminal window type **"dotnet fsi"**, enter your code terminated by "**;;**" "**#quit;;**" to quit.
2. Create a file.fs containing F# code and then enter "**dotnet fsi file.fsx**" in the terminal window.
3. Create a file.fsx, select lines of code and then press <alt><enter> the code will execute in the terminal window.
## Example of method 1
![Interactive Method 1](https://github.com/BNU-Comp/FSharp/blob/main/images/fsi-01.jpg)
## Example of method 2
![Interactive Method 1](https://github.com/BNU-Comp/FSharp/blob/main/images/fsi-04.jpg)
## Example of method 3
![Interactive Method 3](https://github.com/BNU-Comp/FSharp/blob/main/images/fsi-03.jpg)
