While the pure TCP/IP Network class is developed, a temporary solution will be implemented so that other aspects may be developed. To keep from interfering with the other netcode, the temporary netcode will follow a simple specification that the future netcode can mimic so that they will be fully interchangeable.


# Methods
### SendMessage
    public void SendMessage(Object object)
SendMessage sends an object to the server. The object must support XML serialization.

    public void SendMessage(String message)
For greater flexibility later, this overload of SendMessage allows sending the message as a String, allowing the program to do custom serialization if needed.

    public Object GetMessage()

Fetches the oldest message in the buffer/queue, in a first-in-first-out order. This message should be a deserialized object if the message is in an expected serialized format. Otherwise, the returned object should be the raw message as a String.

# Fields

    String ServerAddress
The network address of the server in IP:Port format.

    String Credentials
The username and password of the message sender, delimited by a new line character, i.e. "username**/n**password". If no username or password are needed, use a single space instead.