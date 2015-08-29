While playing, the client goes through different states. This is not a linear process, which can have various reasons: The player could log in, click "play" on a character, use the "switch character" button in the main menu, etc. Taking this into account, I suggest the following diagram to establish a precise naming convention on which "phase" the client currently is in.

All the session changes in brackets must not affect the session phase, since the server is no longer responsible for the client session. 

								|---------------|---------------|---------------|---------------|
								|   CONNECTED   |   LOGGED IN   |    PLAYING    |    INWORLD    |
	-----|----------------------|---------------|---------------|---------------|---------------|
	AUTH |  CONNECT         ----+--->           |               |               |               |
	AUTH |  LOGIN               |           ----+--->           |               |               |
	AUTH |  DISCONNECT      <---+----      (<---+----)          |               |               |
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