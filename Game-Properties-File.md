Games are added to the _Server_ with `.properties` files from Java. All of the following explained fields have to be in the games `.properties` file. If any field is missing the game is not added to the _Server_.
## Fields
### file.server
This field refers to the filename of the packed gamefiles in the gamefolder of the _Server_. This can not be emtpy.
### exe.file
This field refers the relative path of the `.exe` to start the game. The relative path must be within the gamefolder of the game to start.
### exe.server
This field refers the relative path of the `.exe` to start a server. The relative path must be within the gamefolder of the game to start a server. If no extra `executable` is needed/available leave this field empty.
### exe.param
This field refers to the passed command-line arguments of the game. They are only passed if the game is started or a client tries to connect to a server. For server command-line arguments see [exe.server.param](exe.server.param)
### exe.server.param
