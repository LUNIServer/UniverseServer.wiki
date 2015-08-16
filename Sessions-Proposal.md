While playing, the client goes through different states. this is not a linear process and can occur have various reasons. The player could log in, click play on a character, use the "Switch Character" button in the main menu, etc. To account for this and to establish a precise naming convention on which "Phase" the client currently is in, I propose the following diagram.

All the session changes between brackets should not occur, because the user has already
been redirected to another server, so that these should not take effect

								|---------------|---------------|---------------|---------------|
								|   CONNECTED   |   LOGGED IN   |    PLAYING    |    INWORLD    |
	-----|----------------------|---------------|---------------|---------------|---------------|
	AUTH |  CONNECT         ----+--->           |               |               |               |
	AUTH |  LOGIN               |           ----+--->           |               |               |
	AUTH |  DISCONNECT     (<---+----)     (<---+----)          |               |               |
	~~~~~|~~~~~~~~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|
	CHAR |  LOGIN REQUEST       |               |           ----+--->           |               |
	CHAR |  DISCONNECT      <---+----       <---+----      (<---+----)          |               |
	~~~~~|~~~~~~~~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|~~~~~~~~~~~~~~~|
	WRLD |  CHANGE WORLD        |               |               |           <---+----           |
	WRLD |  LEVEL LOADED        |               |               |           ----+--->           |
	WRLD |  CHAR LIST REQ       |               |           <---+----       <---+----           |
	WRLD |  DISCONNECT      <---+----       <---+----       <---+----       <---+----           |
	WRLD |  LOGIN REQUEST       |               |           ----+--->           |               |
	-----|----------------------|---------------|---------------|---------------|---------------|