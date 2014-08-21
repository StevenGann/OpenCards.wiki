### Core Architecture

The core OpenCards library contains the classes required to model the entire game.

- Card: A simple white card. Contains fields for text content and the title of the booster deck it came from.
- BlackCard: The round-initiating black card. Contains fields for text and origin like Card, but also carries a number representing how many white cards can be used to respond.
- Deck: An object containing lists of Card and BlackCard object, as well as a string for the title of the deck. This is mostly for storing decks in files and manageing decks within the server.
- Response: An object containing a number of white Cards. This object is assembled in the Client and sent to the Server once every round. The Server then sends a copy of every Client's response to every client.
- GameStatus: This object is sent from the Server to the Client to inform the client of the current responses, player list, player scores, and who's turn it currently is.

=======
###Network Protocol

In the interests of demonstrating pure OOP, the network communications model is simply a virtual recreation of the actions that take place during an actual card game.

- Server sends GameStatus to every Client, containing a BlackCard.
- Server sends several Cards to every Client.

- Client pack one or more Cards into a Response and sends it to the Server.
- Server sends a GameStatus to every client whenever a Response is received.
- Server waits until it receives Responses from every Client, and then sends all Responses to every Client.

- Server sends a GameStatus to every client to reflect updated scores and turn status.
- Server deals out one or more Cards to every Client.

- Client pack one or more Cards into a Response and sends it to the Server.
- Server sends a GameStatus to every client whenever a Response is received.
- Server waits until it receives Responses from every Client, and then sends all Responses to every Client.

- Repeat