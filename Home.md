# Blazor 8 Web Apps Tutorial
## Using Git in Visual Studio Code
[Source Control with Git in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)     
This is a good resource to explain the different commands used in source control with Git in Visual Studio Code.  However it fails to explain how to put a full Blazor 8 project in a Git Repository.
## Visual Studio & Visual Studio Code
1. A Blazor 8 App created in VS (Visual Studio) and added to a GitHub repository can be opened and run inside VS Code.
2. A Blazor App created in VS Code and added to a GitHub repository cannot be opened in VS without requiring 27 changes be commited.
## Visual Studio Code 
### Creating a new Blazor 8 Web App
![Image YouTube Video](https://github.com/DerekPeacock/Blazor8ServerApp/blob/master/wwwroot/images/wiki/VSCode%20Video%201.jpg)[YouTube Video: Visual Studio Code Blazor 8](https://www.youtube.com/watch?v=w471kefKdRc&ab_channel=GavinLon)
1. Make sure .NET 8.0 has been installed
2. In the terminal window Type **dotnet --info** to see all the .NET version installed
3. Make sure that you are in your source folder (cd source)
4. Type **dotnet new blazor -o ProjectName**
5. Type **dotnet run** and then click on the local host link
### Creating a Blazor Front End
[YouTube Video: Blazor Course for Beginners by Julio Casal](https://www.youtube.com/watch?v=RBVIclt4sOo&ab_channel=JulioCasal)    
This course uses VS Code and is very good at explaining how best to use VS Code.
For example explaining the difference between the file explorer and the solution explorer.
## Blazor Projects
1. **MammalsOfTheUK:** is a clone of Eduardo's Blazor 7 Server App with SQLite DB and Mammals Index & Details
2. **UK_Mammals:** Blazor 8 App with no pages added
3. **UK_MammalsDP:** Blazor 7 App with Mammals Index page and db
