## First steps
Before starting to edit files it is important to enable file extensions, by default windows does not let you see them, for example a `file.txt` file, the `txt` does not come out by default and you only see `file`, that is just what we are going to do: 

![file 1](https://user-images.githubusercontent.com/38696644/234616977-da5b72ec-d5bb-4521-8b6d-9ef1c2e22361.png)
![file 2](https://user-images.githubusercontent.com/38696644/234616988-837dd3df-bd24-4637-bef8-55e02895c10c.png)

1 - Create a new folder where you want to have the server <br>
2 - Download the [script](https://github.com/rec0veryyy/BOIIIEasyServer/archive/refs/heads/main.zip) and move the .bat file to the folder you created before. <br>
3- Right click on the **bat** file and edit the `BOIIIServerInstallPath=` variable and put the path (after the `=`) where you want your server to be installed, then save the file <br>
4 - Run the script (Without Administrator) <br>
5 - Once the download and server installation process is finished close the window. <br>

Your server is now installed and we could edit it but before that it is time to download the `boiii.exe` client and move it to your server folder for example: `C:\UsersAdministrator\Desktop\Server\UnrankedServer` <br>

❗Important: To have access to the client you must be a sponsor of the BOIII project created by [momo5502](https://github.com/momo5502/boiii) are 5€/$ and you can do it by [Patreon](https://www.patreon.com/xlabsproject) or by [Github Sponsor](https://github.com/sponsors/momo5502)

## Configure your server

The server is in `UnrankedServer` Focus on this folder since it is where we have our server and where we will edit everything necessary.

We start by editing the basics, we need 2 important files to edit, some are those with .bat extension such as `BOIII_MP_Server.bat` (For Multiplayer) or the `BOIII_ZM_Server.bat` (For Zombies) which are executables responsible for starting our server, we choose which we want to edit (You can edit it with your favorite editor) and we have to look at a variable that will be the `GamePort`, here we can set the port that will have our server, you can leave it by default if you want.

Once we have configured the port we save the file, close it and go to the `zone` folder here is where we can edit practically all the settings of our server, depending on if our server is multiplayer/zombies we must edit the respective files.

- For dedicated multiplayer: `server.cfg`
- For dedicated Zombies: `server_zm.cfg`

Once we have edited all our settings that will have our server as the name of the server, maximum players, game mode, maps ... we can move to the most important thing that is to configure our firewall.

## Firewall Configuration

This step is very important because if we do not configure our firewall correctly we will not have access to our server and other people will not be able to connect, and we do not want that to happen, do we? 

The first thing will be to have activated our firewall, then to configure the rules we must press the combination `WIN + R` and run the command `wf.msc`, once inside we must create 2 entry rules.

- The first rule is to allow the executable `boiii.exe` as a program, here are some images in case you get lost in the process.

![](https://user-images.githubusercontent.com/38696644/234612917-5ea15f5d-2991-49b5-92a9-47192d163172.png)
[[https://user-images.githubusercontent.com/38696644/234577104-e3254ee1-cd9f-4094-9775-1058bc01ae6c.png|width=500px]]
[[https://user-images.githubusercontent.com/38696644/234618357-f7f9ed35-d731-443a-a971-f0ee69d292a1.png|width=500px]]

[[https://user-images.githubusercontent.com/38696644/234617541-b2aeb8c6-dda8-4901-8dcd-50a64ce90b56.png|width=600px]]
[[https://user-images.githubusercontent.com/38696644/234617544-f15bc13f-fe1b-426b-8662-b14a0870e0f3.png|width=600px]]<br>

Finally we can put the name we want for example Boiii

- Now we will do the same but instead of creating the rule to allow a program we will do it for a port, the steps are practically the same, we will choose `UDP` and in the box `Specific Ports` we will put the port that we put in the variable `GamePort`, finally we will choose the name and description that we want for example.... `Boiii UDP Ports`
<br><br>

❗Now you must open in your router the same port that you chose before because if you don't do it, other people will not be able to connect to your server and it will not be visible in the server list, remember that you must only open it by `UDP`.

PD: thanks to Fry Ops for providing some images 👍🏼 <br>
If you see the need to modify something in this wiki you can comment it and it will be updated
