##To Do:

Things that need to be accomplished are followed by the target version, based on necessity, complexity, and importance.

- 1.0: Essential for basic play
- 1.1: Would greatly improve quality of gameplay
- 1.2: Should be included, but not as important as other tasks
- 2.0: Stretch goal, not even worth considering until every other task has been accomplished

==========
### Client:

- Implement TCP communication [1.0]
- Implement chat [1.1]
- Implement client/server deck sharing [1.2]
- Provide interface to let players participate in booster deck selection process [1.2]
- Add option for card czar to select a tie [1.1]
- Improve support for overly long Card text [1.1]
- Linux client [2.0]

==========
### Server:

- Implement TCP communication [1.0]
- Implement core game logic [1.0]
- Implement chat [1.2]
- Implement a deck manager [1.1]
- Implement client/server deck sharing [1.2]
- Prevent cheating by keeping local record of every client's hand [1.1]
- Linux server [2.0]

==========
### Editor:

- Implement merging of deck files [1.0]
- Replace spreadsheet-style interface with a graphical representation like in the Client [1.2]
- Add import/export methods for CSV and other common formats used by other social card games [1.1]
- Linux editor [2.0]

==========
### Core:

- Clean up core classes for efficient serialization [1.0]
- Devise system for maintaining integrity of deck files, i.e. embedded checksum, encrypted merge history [1.1]
- Add field to deck files to track number of client/server transactions for pollination modeling [1.2]

==========
### Network:

- Allow for full network communication separate of server logic. [1.0]
- Add support for Little Endian systems. [1.1]
- Add extra layers of error checking. [1.1]
- Add support for ping speed detection. [1.2]
- Convert all use of TcpClient and TcpListener to simple Sockets. [2.0]

==========
### General:

- Clean up code documentation [1.1]
- Finalize log, icon, and Windows Metro tiles [1.1]
- Overhaul use of the OpenCards.dll library to allow selecting game formats by selecting different DLLs [2.0]
- Encapsulate all game rules and definitions entirely within the OpenCards.dll library [2.0]
- Implement shared deck pool between all programs [1.0]
