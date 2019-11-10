### Sprint 1; Set up the project.

**Day 1;** All group members met up after programming lecture. Here the idea of the game was decided upon and basic UML diagrams werecreated, here both the class diagram and use-case diagram. Most of the day was focused on thinking about functionality of the program. A git repository was also created for the client side.

**Day 2;** A quick basic class diagram and user case diagram was created to finalize the structure and behavior of the client program. Afterwards coding on the client program was started. The basic functionalities were incorporated into the game, such as the main class, player class and dice class.

**Day 4;** The first version of the client program was almost done. Some minor gameplay mechanics were still missing such as the ability to end the game by lifting and the round system. There were held off on until work on the server had started.

### Sprint 2; Connect with server.

**Day 1;** Programming on the client program began once more this time with the goal of adding the ability to join and send/receive data from the server program. The group members discussed how the relationship between server and client should be. What functionalities should the client have and what should the server have.

**Day 4;** It was succeed in making the client connect with the server. At the beginning there was troubles with making it revive data as some syntax came back changed our corrupted.

**Day 5;** The previous mentioned issue was solved and the server was able to send and receive data with no problems. Methods and classes were changed majorly as multiple function in the player class was moved over to the server side.

### Sprint 3; Debugging the client.

**Day 1;** It was found out there existed multiple problems when trying to play the game. As the client was unable to reach the main part of the code and instead was stuck in the "waiting" face. As such debugging had begun.

**Day 3-5;** Debugging continued for both the client and server to try and fix the multiple problems in the code.

**Day 6;** Progress was finally made as it was possible to get into the beginning of the main part of the code. Although it was not possible to fix all the problems. A hasty decision was made to start over. It was found out that the main problem with all of the bugs was the structure in both the client and server.

### Sprint 3; Finishing the game.

**Day 1;** As the group were starting over pressure was on, luckily the group was able to reuse some parts of the code. As the group now knew what to not do, the progress went slow but progress was still being made. A more robust structure for the client was created.

**Day 2;** Two clients were able to join the server and be detected as different once, it was now no longer possible to start the game when only a single client was connected. 

**Day 7;** Some minor changes were made to the client program such as the option for up to three client to exist individually. After a clean up of the code and deletion of unnecessary things the client program was complete.