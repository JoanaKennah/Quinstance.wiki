# Hosting a Game:
* Start of understanding how to implement game sessions
* We decided to use sessions as the baseline that everything can connect to (e.g. host, game itself and room code) as we liked the idea of using lobbies
* We figured the host would be another user of the game, rather than just a random screen, hence why it has details of a user (such as username)
* The idea was that one game could be made into a lobby multiple times (not at the same time, but with a chance of being played again at a later date), so we decided to also create temporary room codes (acting as lobby codes)
* This is also why session stores all the in-game information (such as points and winners) rather than the game itself
<img width="620" height="700" alt="IMG_9841" src="https://github.com/user-attachments/assets/731a4a59-9c53-4798-8963-a85812212f8d" />

# How Questions are Stored:
* Hypothetically, a question can belong to multiple quizzes (if the user decides to duplicate questions over), and obviously a quiz will have multiple questions
* This led to a many-to-many scenario which we solved by adding a "Quinstance" that would store the information to tie certain questions to certain quizzes (using the IDs of both quiz and question)
* We also decided to separate the information in session, so that there was a separate table storing game information for a player (such as the score)
<img width="600" height="700" alt="IMG_9842" src="https://github.com/user-attachments/assets/cc6843c8-24c9-4823-bdf9-eba479bdd7cd" />

# Draft 1:
* Now that we had mostly figured out the basics of the database, we constructed a first draft
* Everything stayed mostly the same other than some small things: host wasn't a separate table. We decided to make users the connection to the quiz, and sessions run off purely the game information rather than any user information
* This did later lead to a coding problem of making sure that the host's username could not be a client username (so host's can't join their own games)
<img width="700" height="575" alt="IMG_9843" src="https://github.com/user-attachments/assets/d9218d90-65c0-44cf-a358-188a46eabef6" />

# Normalising Draft 1:
* The next thing to do with our draft was to check it was normalised
* In UserScore, we added in a scoreID to use as the primary key
* In Quinstance, there also had to be a quinstanceID as the primary key
* To keep in normal form, the table Questions couldn't also include the answers and so a new table had to be created that could store the answers and be connecting to Questions via a foreign key
* One issue we had while coding this, was that we couldn't use a username as a primary key so we had to switch to a userID as the primary key
* This was because a string couldn't be a primary key
* We decided to use the userID as the primary key and use backend to make sure that usernames were unique
<img width="600" height="500" alt="IMG_9845" src="https://github.com/user-attachments/assets/d8ad208a-94e0-43b3-a96b-c666f9806fec" />

# Draft 2:
* This included our changes due to normalisation
<img width="650" height="575" alt="IMG_9846" src="https://github.com/user-attachments/assets/2742234d-5768-41df-8348-18e6a1eca1fd" />

# Final Database:
* This is our final database, that includes other attributes we didn't originally have
* One example is "isGhost" due to the nature of how our quizzes and minigames work
* Along with timestamp due to networking between clients and hosts for points, and timers for how long to answer a question (or how long a minigame lasts)
<img width="1179" height="557" alt="IMG_9847" src="https://github.com/user-attachments/assets/a9704090-0867-4cdb-bd77-4c6d1b21ec48" />