Text that should be entered into the terminal as shown is marked with bold (e.g. **broadcast**). Italic text are examples of what could be entered into the terminal (e.g. **morse** _A message!_).

# Messaging

## broadcast
Broadcast sends a message to ALL users.

**Usage**
* **broadcast**
* Enter the name of the sender. Press enter without any input to send a message without a name.
* Enter a line and press enter. Repeat this as many times as you want. Press enter without any input to continue on.
* Double-check the preview of the message. Enter **yes** to accept the message. Enter anything else to cancel the command.

## importantmsg
Importantmsg sends a message to ALL users. It has more visual flare and the option of sending part of the message as morse code.

**Usage**
* **importantmsg**
* Enter the device ID of the device you want to send the message to. Press enter without any input if you want to send it to all users.
* Enter a line and press enter. Repeat this as many times as you want. Press enter without any input to continue on. NOTE! The first line will be sent as morse code, if you choose to. Keep it fairly short.
* Double-check the preview of the message. Enter **yes** to accept the message. Enter anything else to cancel the command.
* Enter **yes** if you want to send the first line of the message as morse code (sound and symbols). Enter anything else to send the message without morse.

## morse
Morse sends morse signals (sound and code) to all users.

**Usage**
* **morse** _sos_

## msg
Msg sends a message to the room the user has selected. Every user in that room will be able to read it. See command **room** on how to select a room.

**Usage**
* **msg** _Hello, everyone!_

## whisper
Whisper sends a message to one specific user. Only that user will be able to read it.

**Usage**
* **whisper** _UsersName_ _Hello!_

# Rooms

## createroom
Createroom creates a chat room which users can join. The creator will automatically start following the room.

**Usage**
* **createroom* _roomName_
* Enter a password to protect the room. Users will need to enter this password to be able to join the room. Leave it empty and press enter if you don't want to set a password.
* Repeat the password if you chose to enter a password in the previous step.

## follow
Follow makes the user follow a new room. The user will receive all messages sent to the room in its feed. The room will not be set as the user's selected room (see command **room**).

**Usage**
* **follow** _roomName_
* Enter the password for the room. Some rooms require no password.

## myrooms
Myrooms shows all the rooms the user is following and/or has created.

**Usage**
* **myrooms**

## removeroom
Removeroom allows the user to remove a room that the user has created.

**Usage**
* **removeroom** _roomname_
* Enter **yes** to remove the room. Enter anything else to cancel the command.

## room
Room switches the user's selected room. The selected room is the one that the user will send messages to and the one that is shown on the bottom left of the screen. The user has to be following the room to use this command on it.

**Usage**
* **room** _roomname_

## unfollow
Unfollow will unfollow a room for the user. The user will no longer receive messages sent in the room in your feed.

**Usage**
* **unfollow** _roomname_

# misc

## clear
Clear clears the screen of all text.

**Usage**
* **clear**

## help
Help shows all available commands and suggestions on how to use the terminal.

**Usage**
* **help**

## list
List lists users, rooms or devices, depending on the input from the user.

**Usage**
* **list users** lists all users and shows which ones are currently online  
OR  
* **list rooms** lists all rooms  
OR  
* **list devices** lists all registered devices and the last user which logged on to each device 

## logout
Logout logs out the user.

**Usage**
* **logout**

## mode
Mode changes the input method, depending on user input. Default mode is cmd mode. 

Cmd mode interprets everything written as commands. The user has to use **msg** to send a message.

Chat mode interprets everything written as messages. The user no longer has to use **msg** to send messages, but the user will have to prepend commands with **-** or **/** (e.g. **-mode**)

**Usage**
* **mode chat**  
Command used in chat mode: **-mode cmd**  
Message sent in chat mode: **Hello!** Note the absence of **msg**  
OR  
* **mode cmd**  
Command used in cmd mode: **mode chat** Note the absence of **-**  
Message sent in cmd mode: **msg Hello!**

## password
Password changes the user's password

**Usage**
* **password**
* Enter your old password
* Enter your new password
* Repeat your new password

## time
Time shows the current time (taken from the server)

**Usage**
* **time**

## weather
Weather shows the weather today and a couple of days in the future

**Usage**
* **weather**

## whoami
Whoami shows information about the user

**Usage**

## history

**Usage**

## locate

**Usage**

# Blodsband event specific

## uploadkey

**Usage**

## chipper

**Usage**

## hackroom

**Usage**

## addencryptionkeys

**Usage**

## addentities

**Usage**

## moduleraid

**Usage**

# Admin

## banuser

**Usage**

## unbanuser

**Usage**

## updatecommand

**Usage**

## updatedevice

**Usage**

## updateuser

**Usage**

## verifyuser

**Usage**

## updateroom

**Usage**