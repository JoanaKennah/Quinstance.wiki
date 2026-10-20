# Meeting 1: 
## Edward Boyle 8.04 - 19/02 - Ethan, Emily, Joana
Focus
* Discuss ideas for the project

Game Ideas (from Jackbox):
* Trivia Murder Party (favourite idea)
* Tee K.O. (most likely difficult because of the graphics part of it)
* Fibbage / Quiplash

General:
* Maybe 2 modes
* One for young children (KS1-KS3)
* One for older children (KS4-KS5 and University)

Persona Ideas:
* Educational games for teachers/professors
* Entertainment for teachers/professors
* University students (for practise or for fun)
* Family game night when the family has young children

User Stories and Acceptance Criterias:
* x3-4 Stories for each persona
* x1 Acceptance Criteria for each story

Email Questions for Amy:
* Confirm referencing style
* Accessibility - how much is required?
* Games - from Jackbox, is this allowed as inspiration?

# Meeting 2:
## Edward Boyle 8.04 - 23/02 - Ethan, Emily, Joana
Focus: 
* Preperation for meeting Product Owner Amy

To Do:
* Email Amy for tomorrow's meeting (at 11:25 am)
* Start to design the database
* Design sprint #1 wireframes

Sprint 1:
* Homepage
* Able to login and signup
* Directed to a student or a teacher dashboard

Database Ideas:
* Accounts should have age specifications
* Questions as objects
* Internal ID for local games and "rooms"
* Temp record of in-use game codes
* CSV file of questions (question_id, question, answers, age_rating)

# Meeting 3 (Product Owner Meeting 1)
## William Bragg seating area - 24/02 - Ethan, Emily, Joana
Focus:
* Discuss our Database plans with Amy and ask for feedback
* Present slides Emily made explaining our Product idea

Feedback:
* Original plan was to store questions in a csv file due to not wanting to have too many records in Database. Amy said this wasn't necessary and to store everything in the database
* Wants the focus to be more towards Education as Amy is a teacher herself (would need to replan Personas/User Stories/Acceptance Criteria)
* Happy for us to do something quiz related
* Suggested users could upload questions from csv files

# Meeting 3.5
## Edward Boyle 8.04 - 26/02 - Ethan, Emily (via call), Joana
Focus:
* Security so students can't access teacher dashboards
* Timing (for questions and selecting an answer)

Stretch Goals (that we want to do):
* Additional games
* Game lobby
* Organised tournaments
* In-game chat (if time/if wanted by client)

# Meeting 4
## Edward Boyle 8.04 - 03/03 - Ethan, Emily, Joana
Focus:
* General meeting to discuss Technical Ideas/Coding Styles

Ideas:
* Toggle for themes (like trivia murder party and gold quest)
* Pebble for frontend
* EXPOSED for database
* Kotlin for backend (routing and such)

# Meeting 5
## Edward Boyle 8.05 - 05/03 - Ethan, Emily, Joana
Focus:
* General meeting to discuss what we've done so far

Goals:
* Sprint 1: login/signup (COMPLETED)
* Sprint 2: creating/playing a quiz and view all quizzes (CURRENT)

# Meeting 6
## Edward Boyle 8.03 - 10/03 - Ethan, Emily, Joana
Focus:
* Plan next Sprints for project
* DATABASE COMPLETED! (Discuss)

Future Sprint Ideas:
* Sprint 3: create a lobby and add in themes (e.g. dark mode)
* Sprint 4: minigame ideas and viewing user's previous scores
* Sprint 5: (maybe) chatbox

# Meeting 7
## Edward Boyle 8.03 - 12/03 - Ethan, Emily, Joana
Focus:
* General meeting to discuss what our next goals are

Security
* Maybe cookies to separate students from teachers
* Any other options (maybe ask Amy)?

To Do:
* Ethan - update database
* Emily - in-game chat research and routing between peb files
* Joana - complete the remaining peb files, look into how to implement cookies

# Meeting 8
## Edward Boyle 8.04 - 19/03 - Ethan, Emily, Joana
Focus: 
* General meeting to discuss progress
* Plan what to discuss with Amy tomorrow (technical and client questions)

To Do:
* Add a log out button to dashboard peb files
* Add lang = "en" to peb files to ensure no WCAG violations
* Discuss what kind of methods we could use for Networking (e.g. sockets, user sessions, etc)

# Meeting 8.5 (Product Owner Meeting 2)
## Edward Boyle 8.04 - 23/03 - Ethan, Emily, Joana
Focus:
* To discuss Technical questions we have around networking (asking Amy the Module Leader) and Client related questions we have around Trivia Murder Party (asking Amy the Product Owner, murder party (now minigames) for top 10 or bottom 10 players?)

Meeting with Amy:
* Technical
  * Could use sessions instead of cookies
  * Can discuss with other teams how they're using websockets
  * Recommended to use Wave for Accessability checks - avoid AxeDevtools
  * Do Unit Testing!!
  * Do UX Testing!!
* Client feedback
   * Potential stretch goal: Allow teachers to create a group of student accounts by importing a file.
   * Suggested score could be based off time taken to answer the question (e.g. fastest person gets more points)

# Meeting 9
## Health Sciences Library Room 1 - 26/03 - Ethan, Emily, Joana
Focus:
* Discuss progress with stretch goals
* Assigns tasks to do over Easter

Sprint Goals:
* Sprint 1: COMPLETED
* Sprint 2: COMPLETED
* Sprint 3: networking (sending answers and client timing as host)
* Sprint 4: minigames and viewing user's statistics

Over Easter:
* Ethan - database testing and minigame wireframes
* Emily - networking and routing for minigames
* Joana - peb files for minigames (spooky theme and default theme)
* Emily/Joana - routing for view statistics (user's previous scores)

{ Online discussions have taken place during this time, see Issues from Non-Meetings }

# Meeting 10 (Product Owner Meeting 3 and General Meeting)
## William Bragg 2.07 - 28/04 - Ethan, Emily, Joana
Focus:
* Reconvene after Easter break, discuss what we have done
* Set clear goals for next few weeks
* Show Amy what we have so far and ask for feedback (based on look of the game, if we need to add more complexity, etc)

Feedback from Amy:
* Pick one or the other: minigames or mini games (Ethan)
* Start with unselected minigames when toggled on in lobby settings (Emily)
* Refactor Routing.kt (Emily if she can't do Words minigame, Ethan if not)
* Add information to minigames on selection (Joana)
* Destruction tests (Joana)
* Add gradients

What's left to do:
* Started adding Issues to Project Board (per Amy's suggestion) (view them there)

Goals:
* Start on documentation
* Email confirmation for signing up
* Start completing Issues (bugs, documentation, improvements, feedback, etc)

# Meeting 11
## Bragg 2.07 - 01/05 - Ethan, Emily, Joana
Focus:
* Go over Issues assigned to everyone last meeting
* Go through mark scheme and discuss current progress
* Discuss next steps

Completed:
* See Issues tab on Github repo

# Meeting 12
## William Bragg 2.07 - 05/05 - Ethan, Emily, Joana
Focus:
* General meeting to discuss next steps
* Assign remaining Issues and tasks

Coding:
* Add description of minigames of intro minigames server side
* Add test for minigame source files
* Add logo to welcome page and how to play page
* Ensure minigames is one word on all UI
* Add filters to view quizzes (by category and by keystage)
* Sample accounts (x1 teacher, x3 students) with some quizzes

Documentation:
* Upload wireframes
* Create a poster
* Add details to meeting notes
* Finish retrospectives

# Meeting 13
## William Bragg 2.07 - 07/05 - Ethan, Emily, Joana
Focus:
* Run through remaing PRs
* Discuss final Issues that need doing
* Discuss any Documentation that needs doing 

To-Do:
* More commenting on Sockets.kt (Emily)
* Upload wireframes and additional notes on them to the Wiki (Ethan)
* Write up Accessibility changes through testing with WAVE and Playwright testing (Joana)
* Update README file on the repository (Ethan)

# Meeting 14
## Teams - 08/05 - Ethan, Emily, Joana
Focus:
* Run through Issues/PRs completed since yesterday
* Go through mark scheme and discuss current progress

To-Do:
* Finalise commenting on Routing files (Emily)
* Finalise documentation ready for submitting (Ethan + Joana)
* Run gradlew tests, ktlint, check, everything! (Ethan)
* Approve remaing PRs (Joana)
* Run through game flow on main to double check everything is in order
* One final call at 4pm to check everything one last time :)