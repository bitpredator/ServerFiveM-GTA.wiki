 Welcome to the ServerFiveM-GTA wiki!

**INSTALLATION WINDOWS**
1. Create a new directory (for example C:\MyServer\server), this will be used for the server binaries.
2. Download the current recommended master branch build for Windows from the [server binaries ](https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/)
3. Extract the build into the directory "server" previously created. Use any third-party archiving tool (such as WinRAR or 7-Zip) to open the .7z file
4. Create a server-data folder in "MyServer"
5. Now you will need to download the server-data package that is provided to you on our GitHub and insert it in the MyServer folder
6. Create the license key of your server and insert it in the file server.cfg string 15 [keymaster fivem](https://keymaster.fivem.net)
7. Create your start.bat inside the server-data folder and use it to start your server, example string to insert inside the start file C:\MyServer\server\FXServer.exe +exec server.cfg
8. load the database that has been provided to you es_extended.sql (for the correct functioning of the database it is necessary to have the following programs) [xampp](https://www.apachefriends.org/download.html) [HeidiSQL](https://www.heidisql.com/)

