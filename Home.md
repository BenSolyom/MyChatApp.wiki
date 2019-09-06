# About the My Chat App:

The app was created using Android Studio and Firebase. The project took approximately 24-28 hours to make.

## Utilized Firebase features
* Authentication - For handling Facebook and Google log in.
* Database - For storing messages sent in the chat in a database. The architecture of the database is as follows: "Messages" is the root element, which has the names of chatrooms as children (only chatrooms with at least one message record in them). The chatroom elements have message objects on their own as children, each of them identified by a unique key, and storing all the information about the messages (sender's username, text of the message, timestamp of the message, name of the containing chatroom and type of the message).
![](https://imgur.com/a/SAX7NvX)
* Storage - For storing images sent in the chat in a database.

## The Java code
The Java code is divided 4 packages: splash, login, lobby and chatroom.

### 1.  splash:
* File(s): SplashActivity.java
* The splash activity, which is shown upon starting the application. If the user is not logged in yet, it will start up the login activity. If the user is already logged in, it will start up the chatroom lobby activity instead.

### 2.  login:
* File(s): LoginActivity.java
* The Login activity, providing the options to log in with either a Facebook or a Google account. If the login is successful, the chatroom lobby activity will start up. If not, an error message is shown to the user.

### 3.  lobby:
* File(s): Chatroom.java, ChatroomAdapter.java, ChatroomLobbyActivity.java
* ChatroomLobbyActivity provides the list of predefined chatrooms in the application (sorted by latest message), using a Recycle View (populated by ChatroomAdapter, with Chatroom objects). The user can enter any chatroom by tapping on the chatroom item in the list. This activity also has a logout button, which logs out the user of the application.

### 4.  chatroom:
* File(s): Message.java, MessageAdapter.java, ChatActivity.java
* ChatActivity provides chat functionality in a chatroom, making it possible for the user to send, receive messages (all messages are stored in a Firebase database), and upload images. The conversations are displayed using a Recycle View (populated by ChatroomAdapter, with Chatroom objects). Predefined avatar images for the sender and receiver users are also shown in the chat.

## XML files:
* Activity layout files: activity_splash.xml, activity_login.xml, activity_chat_lobby.xml, activity_chatroom.xml
* Recycleview item layout files: list_item_layout.xml (for the list of chatrooms in the lobby), message_layout.xml (for the individual chat messages in the chat)
* Animation files: fade_in.xml, fade_out.xml (fade transition between the splash activity and the login/lobby activity)

## Missing features

Due to time and expertise constraints not all requirements have been fulfilled.
* Can't load more messages in a chat room by scrolling.
* Push functionality not implemented.
* Images can only be uploaded to the Firebase storage, but cannot be retrieved.

## Known bugs

Some bugs were left unresolved.
* Upon sending images (either from gallery or camera) the already loaded text messages are loaded again below the sent image.
* The log out button brings the user to an empty activity instead of the login screen, the app has to be restarted to reach the login screen again.
* In empty chatrooms the first message will be sent twice.
