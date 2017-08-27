# Commands

## Client Commands

For all colors where RED is used, the following list of colors may also be used:  

     ORANGE, YELLOW, GREEN, BLUE, PURPLE, LIGHTBLUE, DARKBLUE, MAROON, PINK, DARKGREEN

#### Message Customization

- |BGRED –– Usage: This message will have a red background|BGRED  
  Description: Sets the background color of a message. Refer to the list above for color options.

- |bgrgb(r, g, b) –– Usage: This message will have a black background|bgrgb(0,0,0)  
  NOTE: Text will appear as the inverse of the background color when using this command.  
  Description: Sets a custom background color of a message.

- |RED –– Usage: This message will have red text|RED  
  Description: Sets the color of text in a message. Refer to the list above for color options.

- |rgb(r, g, b) –– Usage: This message will have blue text|bgrgb(0,0,255)  
  Description: Sets a custom color for the text in a message.

- |weight(x) –– Usage: This message will have border five pixels wide around it|weight(5)  
  Description: Displays a border of a specified width around a message. The border color will always be slightly darker than the message's background color.

- |countdown(x) –– Usage: This message will disappear after 100 frames|countdown(100)  
  Description: Sends a "secretive" message that will disappear for all users after a set amount of time. The server still logs these messages.

- |UC –– Usage: this message will be all uppercase|UC  
  Description: Changes all characters in a message to uppercase, including the username.

- |LC –– Usage: THIS MESSAGE WILL BE ALL LOWERCASE|LC  
  Description: Changes all characters in a message to lowercase, including the username.

#### UI Customization

- light|MODE
- dark|MODE  
  Description: Changes overall theme of the client. The mode is stored in a text file so as to preserve a user's decision upon closing the app.

#### User Configuration

- |CHANGENAME –– Usage: Steven|CHANGENAME  
  Description: Updates a client's username and stores the new name in a text file so as to preserve the user's decision upon closing the app. The list of online users is updated to match the new name.

## Server Commands

The server shares the same message customization commands as the client, however no colors, borders, or text colors will be shown in the console; all commands will be written as they are seen here.

    ex: 8/27/2017 | 1:155:44 | Steven joined the chat!|BGBLUE|weight(5)

#### User Management

- |KICK –– Usage: Steven|KICK  
  Description: Disconnects a user from the server.