While the pure TCP/IP Network class is developed, a temporary solution will be implemented so that other aspects may be developed. To keep from interfering with the other netcode, the temporary netcode will follow a simple specification that the future netcode can mimic so that they will be fully interchangeable.


# Methods
### SendMessage
    public void SendMessage(Object object, String Recipient)
SendMessage sends an object to the server. The object must support XML serialization. Recipient is the address of where the message is to be sent, in the format "IP:Port".

    public void SendMessage(String message, String Recipient)
For greater flexibility later, this overload of SendMessage allows sending the message as a String, allowing the program to do custom serialization if needed.

    public Object GetMessage()

Fetches the oldest message in the buffer/queue, in a first-in-first-out order. This message should be a deserialized object if the message is in an expected serialized format. Otherwise, the returned object should be the raw message as a String.

# Fields

    String Credentials
The username and password of the message sender, delimited by a new line character, i.e. "username**/n**password". If no username or password are needed, replace the unneeded field a single space instead.

# Constructors

    Network()
As a matter of style, the Network class should have a default constructor, allowing the programs to specify fields afterward.

    Network(String Credentials)
A convenient constructor for setting the needed field in a single line.

# On the Internal Architecture

Encapsulation and modularity are essential to the design of OpenCards. To this end, the Network class should be able to function entirely with the above methods, fields, and constructors. Because a program may use the Network object in its main thread, any loops or otherwise slow code should be executed on another thread. Infinite loops should especially be avoided in favor of a Timer or, better yet, a proper system of event handlers.