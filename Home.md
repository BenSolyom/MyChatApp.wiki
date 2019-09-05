# About the My Chat App:

The app was created using Android Studio and Firebase.

The Java code is divided 4 packages: splash, login, lobby and chatroom

1.  splash: * File(s): SplashActivity.java
            * The splash activity, which is shown upon starting the application

2.  login:  * File(s): LoginActivity.java
            * The Login activity, providing the options to log in with either a Facebook or a Google account

3.  lobby:  * File(s): Chatroom.java, ChatroomAdapter.java, ChatroomLobbyActivity.java
            * ChatroomLobbyActivity provides the list of predefined chatrooms in the application, using a Recycle View
              (populated by ChatroomAdapter, with Chatroom objects) The user can enter any chatroom and send/receive 
              messages there

4.  chatroom: * File(s): Message.java, MessageAdapter.java, ChatActivity.java
              * ChatActivity provides chat functionality in a chatroom, making it possible for the user to send, receive 
                messages (all messages are stored in a Firebase database), and upload images. The conversations are 
                displayed using a Recycle View (populated by ChatroomAdapter, with Chatroom objects) The user can enter 
                any chatroom and send/receive messages there

Missing features: Due to time and expertise constraints not all requirements have been fulfilled.
             * Can't load more messages in a chat room by scrolling
             * Push functionality not implemented
             * Images can only be uploaded to the Firebase storage, but cannot be retrieved.

Known bugs: Some bugs were left unresolved
             * Upon sending images (either from gallery or camera) the already loaded text messages are loaded again below 
               the sent image
             * The log out button brings the user to an empty activity instead of the login screen, the app has to be 
               restarted to reach the login screen again
             * In empty chatrooms the first message will be sent twice

The project took approximately 24-28 hours to make.