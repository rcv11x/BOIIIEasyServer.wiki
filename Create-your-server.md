## First steps

1 - Create a new folder where you want to have the server <br>
2 - Download the [script](https://github.com/rec0veryyy/BOIIIEasyServer/archive/refs/heads/main.zip) and move the .bat file to the folder you created before. <br>
3 - Run the script (Without Administrator) <br>
4 - Once the download and server installation process is finished close the window. <br>

Your server is now installed and we could edit it but before that it is time to download the `boiii.exe` client and move it to your server folder for example: `C:\UsersAdministrator\Desktop\Server\BOIII\UnrankedServer`


## Configure your server

The server is in `BOIIUnrankedServer` Focus on this folder since it is where we have our server and where we will edit everything necessary.

We start by editing the basics, we need 2 important files to edit, some are those with .bat extension such as `BOIII_MP_Server.bat` (For Multiplayer) or the `BOIII_ZM_Server.bat` (For Zombies) which are executables responsible for starting our server, we choose which we want to edit (You can edit it with your favorite editor) and we have to look at a variable that will be the `GamePort`, here we can set the port that will have our server, you can leave it by default if you want.

Once we have configured the port we save the file, close it and go to the `zone` folder here is where we can edit practically all the settings of our server, depending on if our server is multiplayer/zombies we must edit the respective files.

- For dedicated multiplayer: `server.cfg`
- For dedicated Zombies: `server_zm.cfg`

Once we have edited all our settings that will have our server as the name of the server, maximum players, game mode, maps ... we can move to the most important thing that is to configure our firewall.

## Firewall Configuration

This step is very important because if we do not configure our firewall correctly we will not have access to our server and other people will not be able to connect, and we do not want that to happen, do we? 

The first thing will be to have activated our firewall, then to configure the rules we must press the combination WIN + R and run the command `wf.msc`, once inside we must create 2 entry rules.

- The first rule is to allow the executable `boiii.exe` as a program, here are some images in case you get lost in the process.

[[https://user-images.githubusercontent.com/38696644/234577104-e3254ee1-cd9f-4094-9775-1058bc01ae6c.png|width=500px]]

<img src="https://user-images.githubusercontent.com/38696644/234577104-e3254ee1-cd9f-4094-9775-1058bc01ae6c.png" width="150" height="280">