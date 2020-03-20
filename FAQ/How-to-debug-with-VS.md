
### How to debug the hello world1 with VS?

Solution 1:

a. Set the project named "NFServer" as the startup project

b. Set the debugging command arguments as "Server=GameServer ID=6 Plugin=Plugin.xml"

c. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

d. Run the project named "NFServer" in VS

Solution 2:

a. Set the project named "NFServer" as the startup project

b. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

c. Set the command as "$(SolutionDir)\_Out\Debug\ NFServer.exe"

d. Run the project named "NFServer" in VS, then the server will load all plugins.
