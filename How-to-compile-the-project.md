1. Clone the project and open in Visual Studio
2. Open the Package Manager console.
3. Type `Update-Database -Context ApplicatonDbContext` with the Default project set to BoardGames. This will initialise the ASP.NET Identity database:

![image](https://github.com/user-attachments/assets/6167df56-0e3f-4ce1-a9ee-a4b5758c7414)

3. Type `Update-Database -Context BoardGameContext` and  with the Default project set to BoardGamesContextLib. This will initialise the Application database:

![image](https://github.com/user-attachments/assets/b56a609c-0f86-4503-a482-87deb776f411)

4. Now you can debug the project

