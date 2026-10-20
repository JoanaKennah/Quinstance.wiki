# Issues (raised via groupchat + teams calls)
Screenshots from Joana's device

# 26/03
### Bug Found:
When creating a quiz, the category would get sent to key stage of the quiz table in database.

<img width="575" height="900" alt="IMG_9822" src="https://github.com/user-attachments/assets/50fc1d29-fb0f-476a-8b7a-39e1fc59140e" />

# 27/03
### Solution:
The Quiz table didn't have a key stage attribute to be added in (hence why in the key stage part, only the category information could go there, as there was no key stage to be sent over). The idea was to add key stage, as long as it remained normalised. And you can view our updated database design here (and all in the Database Designs page).

<img width="575" height="900" alt="IMG_9823" src="https://github.com/user-attachments/assets/96a12b13-8a68-465a-af54-b8e018eae812" />

# 05/04
### Issue Raised:
How to score correct answers on points.
### Solution:
We decided to use both correctness of an answer and speed of an answer to calculate how many points a user would gain. Depending on the length of time to answer a question, the amount of points in 10 seconds would vary for a correct answer (as having less or more time to answer would be less or more impressive). After the data is sent back to the host, it would calculate the score and then increment the score in the database so the leaderboard could show the updated score straight away.

<img width="575" height="900" alt="IMG_9825" src="https://github.com/user-attachments/assets/3aef037d-6366-4497-952c-c18620069353" />

# 06/04 - 12/04
### Messages Throughout This Time Period: 
Testing:
* All POST and GET from Routing.kt (responses for missing/invalid, otherwise HTTP responses for now, will later add in an error page)
* Generating a random room code and if it will delete itself after no longer in use
* Timer logic between client and server


Coding/Debugging:
* Game and quizName tied together as a pair in broadcasting - fixes a few issues with "cant init value outside a transaction"
* Add GET for host to show correct answer of a question
* "quizName" replaced by quiz with attributes in a few places for streamlining
* Showing client usernames in the lobby
* Final leaderboard shows at the end of the quiz (not just the in-between leaderboards)
* Adding more consistent commenting to the backend
* Backend for conditional theming in peb files

# 12/04
### Meeting Planned:
A meetings (via Teams) with Ethan and Emily to continue discussing coding, testing and debugging on 12/04

What Was Discussed on 12/04:
* In-depth socketing between client and server; needs one persistent connection per game per player (not just per question)
* Should use a shared object to track host state and broadcast to players (when switching pages)
* Initial test registers new routes dynamically and loops, creates a connection per player per question - would be blocked by server
need to create one consistent connection per player that persists throughout the quiz instead
* GameSession object used track active game and all attributes relating to that session
* To start on testing for the backend (particularly in Routing.kt)

# 13/04
### Meeting Planned:
A meeting (via Teams) to catch up with all four members of the team, to see which sprint to focus on next.

<img width="575" height="900" alt="IMG_9827" src="https://github.com/user-attachments/assets/03d09600-603f-4911-9136-c4a7890c33e7" />

# 14/04
### Solution:
It was decided to start creating minigames (starting with the maths minigame, and eventually moving onto the others (can be viewed on the Wireframes page), along with the ability to edit/delete the current quizzes available. Also to add a view statistics page so a user can see their previous scores in previous quizzes. Lastly, to start on database testing and see how to allow the user to upload questions via a csv file rather than type them all up manually.

<img width="467" height="750" alt="image" src="https://github.com/user-attachments/assets/ebfbc21e-527b-4858-a9a9-65652edcc49c" />

# 16/04
### Bug Found:
Unable to go back to account dashboard after viewing statistics.
### Solution:
Push a return URL to that peb file.
### Other:
All agreed to give more in-detail pull requests so it was easier to understand another person's code and also so there was no confusion over who had fixed what already (so no overlaps or merge conflicts later down the line).

<img width="575" height="900" alt="IMG_9829" src="https://github.com/user-attachments/assets/66c15771-eab7-4685-aa0a-8248ef6c3bad" />

# 17/04
### Bug Found:
When editing settings for the quiz via the lobby, to save or cancel wouldn't work.
### Solution:
This was due to an issue with return URL via POST in Routing. We had to use a GET instead  as another part in Routing to be able to use return URL idea rather than just redirect via /lobby-server.

<img width="575" height="750" alt="IMG_9830" src="https://github.com/user-attachments/assets/5f11c265-bc7b-48c3-8cec-1b5dc3917e26" />

# 18/04
### Issue Raised:
How being a ghost works when not in minigames.
### Solution:
We decided to make it so that once a player becomes a ghost, they keep playing as a ghost until they can get revived. They can only get revived if they get a question right (which does not give them points; instead, their reward is being revived).

<img width="575" height="900" alt="IMG_9831" src="https://github.com/user-attachments/assets/23e99a70-b7a7-48b4-bf10-7fe2847811ae" />

# 19/04
### Bugs Found:
Multiple bugs were found:
* In potions minigame, it was reversed which players were ghosts and which were safe.
* Issue with styling as ghost colour was only switched for spooky theme (from green text to white if now a ghost) and not for default (so also displayed as white rather than the pink text for a ghost in default theme).
### Solutions:
* For the ghosts-safe reversal issues, it was a matter of saving the correct username in correct column of the database as they weren't before (they had been switched around).
* For the colourings, it was adding a ghost colour style for the default theme.

<img width="575" height="900" alt="IMG_9832" src="https://github.com/user-attachments/assets/7ea72e2c-1c84-4c5c-8cb9-0e08d093d103" />

# 20/04 - 22/04
### Bugs Found:
Multiple bugs found:
* CSV-container in add questions peb file was not equal/straight and needed to look more uniform.
* Error for ghosts in potions minigame (seen quoted by Ethan in second text on first screenshot).
* Refactoring Routing.kt as it was getting very long (nearly 2,000 lines of code).
* Warning pop-up for starting a quiz with minigames if less than two players in the lobby (as minigames need a minimum of two players to activate).
### Solutions:
* Correction to sizing and padding for csv-container along with buttons for the container so they are all uniform.
* Being on the wrong currently working branch.
* Separating all routing into different files (e.g. LobbyRouting.kt, QuizRouting.kt, etc).
* A pop-up warning on screen (rather than an alert) to warn the host and choose to "ignore" and play the game or "wait" for more players.

<img width="575" height="900" alt="IMG_9833" src="https://github.com/user-attachments/assets/76bb5865-cf7b-48b4-9ae3-4b166e18e051" />
<img width="575" height="900" alt="IMG_9834" src="https://github.com/user-attachments/assets/5a9cf1da-a039-4658-8071-8dbdf8fb1856" />
<img width="575" height="900" alt="IMG_9835" src="https://github.com/user-attachments/assets/ff71792b-c04d-4534-b969-24e9ebdbb241" />
<img width="575" height="800" alt="IMG_9836" src="https://github.com/user-attachments/assets/d92e69e7-1fab-4c12-8649-beb1d0955d51" />
<img width="575" height="900" alt="IMG_9837" src="https://github.com/user-attachments/assets/20c2de4b-87d3-4229-b2ac-2ebf9ab6d087" />

# 21/04
### To-Do:
A Google Doc was created to split up work between the group. This document will be available to view on the Gradescope submission of the final Repository.

# 25/04
### Issue Raised:
How to confirm for users that they had an account.
### Solution:
To send them a confirmation email (using Joana's email address) - some editing of what to put in the email (such as removing user's password - idea from Ethan).

<img width="575" height="800" alt="IMG_9838" src="https://github.com/user-attachments/assets/f303cf7b-494f-47e7-b874-812cf63ef14a" />

# 26/04
### Issue Raised:
The host can join the lobby, despite being the host, meaning someone can play as host and as client simultaneously. This caused issues with the timers.
### Solution:
As most of our personas would be a case of the host not also playing the game, we decided to add code to ensure the host could not join if it was their lobby. We did see how one of our personas (the student) might require to do this, and so would be a future implementation, if there was more time.

<img width="575" height="900" alt="IMG_9839" src="https://github.com/user-attachments/assets/3d56c695-d37c-467c-9cbc-c0bfcbee5fd1" />