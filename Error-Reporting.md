Please report any bugs that you may encounter here in the issues tracker. Please check any existing issues first if it has already been reported.
When you do that, please provide
- the client log at *\AppData\Local\LEGO Software\LEGO Universe\Log Files*
- the server log (please copy the console output for the time being, will work on a log file soon(-ish)
- a detailed description of what you did, ideally a way to reproduce the error
- A stack trace if it's a server crash an you're running in debug mode

Please upload the logs to a file sharing site like [Pastebin](http://pastebin.com), to prevent massive blocks of text on discussion pages.

### Please note
There are different kinds of "crashes" that can happen, so please pay attention to what happens.

#### Client
- The client get's stuck and doesn't respond anymore
- The client get's stuck while logging in, showing a message, should abort login after a while with an error
- The client returns to the login screen without error
- The client returns to the login screen with an error message in a blue box
- The client just shows a white window (had that once, don't remember when)
- The client crashes/exits, with an error file created in the Log Files directory

#### Server
- The server crashes (in debugging, the crash appears in VS)
- The server displays an error in the log
- The server does not recieve anything/shows nothing in the log