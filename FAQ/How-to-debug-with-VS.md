
### How to debug the hello world1 with VS?

Solution 1:

a. Set the project named "NFPluginLoader" as the startup project

b. Set the debugging command arguments as "Server=TutorialServer ID=0 Tutorial1.xml"

c. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

d. Run the project named "NFPluginLoader" in VS

Solution 2:

a. Open the properties of the project named "Tutorial1"

b. Set the debugging command arguments as "Server=TutorialServer ID=0 Tutorial1.xml"

c. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

d. Set the command as "$(SolutionDir)\_Out\Debug\NFPluginLoader_d.exe"

e. Run the project named "Tutorial1" in VS then you can debug the Tutorial1 plugin.
