# 11/07

Well, I decided that I wanted to change up what I was doing. It might seem crazy, but I have a few reasons that I can share next time I see you. Right now, I was able to build a clean frontend and I have the backend server setup to make calls to the Chess.com API, so when the user inputs a chess.com username, it calls the API and fetches a ton of different stats about their profile. I have a main dashboard game that shows more general stats, and then a games page where the user can see more game-specific stats. I plan on adding a compare feature to compare the stats of 2 profiles together. I feel like there is a lot more I can add to this and I'm super excited to see where I can take it.

jdob: ✅ 

# 11/14

This past week, I created the game review feature where the user inputs a PGN and can analyze the game on the board. I'm using the Stockfish chess engine for analysis and running it on my backend server. I plan on adding a more in-depth move-by-move analysis and enhancing the UI. For the stats and games page, I want to find ways to improve them and bring them to the level of the game review feature, so I will be working on that. And also figuring out another name for the project lol.

jdob: ✅ 

# 11/21

I have improved the game review feature a ton. Instead of displaying profile stats, I'm now allowing the user to put in their username, and then it fetches their 20 most recent games. They can choose to load more but it defaults to 20. Then, of those x number of games, there is an analyze button next to each one that when clicked brings the user to the game review page where their game is reviewed and analyzed. I improved the use of the Stockfish API so now the engine updates in real-time, and it also shows the top 3 possible moves in each position instead of 1. I also added classifications for moves, so there is now a card that tells the user how good the move was with different classifications (best, blunder, inaccuracy, book, etc). I'm using the Lichess API to fetch book moves and comparing it with the current PGN being constructed to check if a move is still "in book". For the other types of moves, I just check how much the evaluation has changed in order to classify a move. For example, if a move barely changes the evaluation, then it is probably the best move. If the evaluation has a drastic change in value, then that move was probably a blunder. This algorithm still needs some work but it is in a good spot right now. I'm also adding an explore page where the user is given a clean, empty board and can make moves on their own and have the position evaluated in real time, so they don't necessarily have to review an already-existing game and can just set up positions on their own.

jdob: ✅  Purely for my own curiosity and this will likely come up in your Sprint 3 review, but what is "book" in terms of classifying a move?

# 11/28

_Thanksgiving Break no status needed_

# 12/05

jdob: ❌ 