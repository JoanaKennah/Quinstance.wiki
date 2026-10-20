# Initial Personas 
## What our original plan was
We originally wanted to create a product that was aimed at a large audience. We started out wanting to make a Quiz hosting website that had teachers, students, friends, and families in mind. After our first meeting with our Product Owner Amy, she discussed how she would like a product that had a clearer audience in mind, specifically teachers and students. 

## What we removed
We removed long distance friends and fun games for university students (although both of these personas could absolutely use our project). This is because we decided to focus on the educational aspect of our game, hence why we added "key stage" as an attribute to a quiz, rather than just grouping it as "kid-friendly" and "for adults", as originally planned. As we geared towards educational tools (that can be fun!), long distance friends might not choose this type of website, nor would university students necessarily use it for fun. However, both personas that were removed can still use our website in their intended way, it simply was not what we were choosing to aim towards.

### Long Distance Friend group (NOW REMOVED)
<img width="1351" height="765" alt="image" src="https://github.com/user-attachments/assets/6310c4bd-a260-497d-9cf8-aeea51ee515d" />
<img width="1332" height="644" alt="image" src="https://github.com/user-attachments/assets/c30eb292-ba62-4921-aae6-c11161ce79c5" />
<img width="1330" height="652" alt="image" src="https://github.com/user-attachments/assets/b7a1c210-8813-4cf6-bb2a-7d8f4042733b" />

### Fun Games for University Students (NOW REMOVED)
[Persona, User Stories and Acceptance Criteria PDF](https://github.com/user-attachments/files/27504058/User.Stories.pdf)


# Persona 1: Education Tool for Teachers/Professors
## Context and Role:
* A teacher is setting up a quiz to help their students learn the content of the subject
* Can display the quiz on the projector and students can join via phones, laptops, etc
* Quizzes need to be educational and appropriate
* Quiz system needs to be accessible for a variety of students they teach

## Pain Points:
* Can't require fast reading or complex format for students with disabilities
* Needs to have a varied amount of quizzes for different key stages and subjects
* At the moment, they don't see the benefit of minigames in other quiz hosting websites.

## Goals and Successes:
* Easy to set up for teachers and students alike
* Students can learn and take enjoyment from it, hopefully boosting their ability to remember information

## Constraints and Non-Goals:
* Questions must be age appropriate and for the correct subjects
* Has to be available on different devices (so displays well on phones and laptops and other)
* Doesn't care about about competition, more about education
* Doesn't care about games between questions, just focused on education

## User Stories:
* As a teacher, I need only my students to join my quizzes through a code, so that I don't have random students playing along
* As a teacher, I need my students to be able to join via any device on them (e.g. a phone), so that I can include every student
* As a teacher, I need to be able to allow a lot of students at once to join the quiz, so no one is forced to not take the quiz
* As a teacher, I need to be able to toggle on/off minigames at any point, so I can decide if they bring value to the quiz or not
* As a teacher, I need to ensure that no unknown or inappropriate users can play the quiz I'm hosting, so there is no disruption to teaching

## Acceptance Criteria:
* Given that a game lobby has been created, when a user enters the code for that lobby, then and only then can the user join that lobby
* Given that a user can play on their phone, the display looks designed for a phone and not just a laptop design on a phone
* Given that users are joining a lobby, when hitting play, then there needs to be a minimum and a maximum amount of players for the website to continue to the game
* Given that a user is hosting a quiz, when deciding the lobby settings before and during a game, then an option to toggle minigames on or off is always available
* Given that users are joining a lobby, when there is an unknown user or a user with an inappropriate username joins the lobby, then they can be kicked from the quiz

# Persona 2: Revision Tool for Students
## Context and Role:
* A student who needs to revise for upcoming exams
* Needs to be able to test themselves on the content without getting too bored of revising

## Pain Points:
* Will most likely have multiple subjects and needs to be able to split quizzes up by that
* Needs to be easy to set up so they can start revising instantly, rather than waste time setting the game up

## Goals and Successes:
* Able to learn all the information needed quickly
* Engaging enough so they don't get too bored and stop learning
* Upload pre-made questions so the time it takes to create questions for a quiz is minimal [[Suggestion from Amy]](https://github.com/JoanaKennah/Group-Project/wiki/Meeting-Notes#meeting-3-product-owner-meeting-1)

## Constraints and Non-Goals:
* Need quizzes to have categories for their different subjects
* Can't spend ages setting up a quiz as this wastes precious revision time
* Doesn't care about finding pre-existing quizzes as making quizzes themselves helps them remember information

## User Stories:
* As a student, I can have a way to separate my quizzes via their subjects, so that I can stay organised when revising
* As a student, I can play my quizzes with my friends (and vice versa), so that I and my friends can help each other in study sessions
* As a student, I can easily set up my quizzes, add pre-made questions [[Suggestion from Amy]](https://github.com/JoanaKennah/Group-Project/wiki/Meeting-Notes#meeting-3-product-owner-meeting-1) and edit them if need be, so that I don't waste time navigating the website or waste time understanding how to use the quizzes.
* As a student, I can filter through quizzes I've created by Category, so that I don't have to waste time looking for a specific type of quiz

## Acceptance Criteria:
* Given that a user wants to create a quiz, when creating it, then there is an option to select a category/subject so quizzes can be sorted
* Given that a user creates a quiz, when they host the quiz for their friends to also play, then they can all see what everyone is doing and how everyone is improving on a leaderboard
* Given that a user wants to add questions to a quiz, when they upload a file of pre-made questions, then they can see these questions added to the quiz
* Given that a user wants to edit a question in a quiz, when they click on a question, then they are able to see the previous information and edit parts of the question (like question text or answers)
* Given that a user wants to find a specific set of quizzes with a specific Category, when they choose which Category of Quizzes they want to see, then the system will filter out and not display any quizzes not in that Category. 

# Persona 3: Educational Entertainment for Babysitters
## Context and Role:
* A babysitter who looks after younger children in the evenings and on weekends
* They need simple, fun and safe entertainment options to keep the children engaged
* Most parents ask that entertainment is educational to improve their child's early development

## Pain Points:
* Children tend to shift focus easily
* They babysit for multiple families of different children age ranges
* Difficult to find child friendly, educational entertainment that isn't overstimulating for children

## Goals and Successes:
* To be able to start a quiz quickly with little preparation time so children won't get bored quickly
* Be able to set up accounts for the children
* Host a quiz that is appropriate for the age range
* Wants to create an educational but fun quiz to appease the children's parents

## Constraints and Non-Goals:
* Has limited equipment (need to be able to play on a singular device like a laptop)
* Children may find educational quizzes boring
* Doesn't care about games that are too difficult for the children they're babysitting
* Doesn't care about playing quizzes themselves

## User Stories:
* As a babysitter, I can separate the quizzes into age groups, so that I can use one website for all the children I babysit rather than use multiple websites for multiple families
* As a babysitter, I can set up accounts for the really young children, so that they don't have that hassle or get bored during the set up [[Suggestion by Amy]](https://github.com/JoanaKennah/Group-Project/wiki/Meeting-Notes#meeting-85-product-owner-meeting-2)
* As a babysitter, I can choose which games I want to include in my quiz, so that I can filter out the games that may be too difficult

## Acceptance Criteria:
* Given that a user has multiple quizzes, when they view their quizzes, then each quiz has an age group rating
* Given that a user is hosting a quiz for younger users, when they're logged on, then they can create accounts for other players (e.g. children who may not be able to add that information)
* Given that a user is hosting a quiz, when they try to join quiz from the same account, then the user is stopped and is shown an appropriate error screen

# Persona 4: Family Game Night
## Context and Role:
* A family who want to play some games with their children in the evenings
* They need games that are kid-friendly and have some elements of education, but not necessary
* Want to use this as a bonding experience as a family

## Pain Points:
* Quizzes can't have inappropriate topics
* Game can't run on too long, so not past the children's bedtime
* At the moment they avoid most quiz websites as they are very overwhelming

## Goals and Successes:
* Want to have family-time together
* Games need to be quick and customisable
* If they want to play longer, they can play multiple quizzes

## Constraints and Non-Goals:
* Limited time to play quizzes
* Easily accessible for children
* Don't want "boring" games to keep the children entertained

## User Stories:
* As a parent, I can control how long the quizzes are (e.g. by skipping questions, selecting shorter time to answer questions, etc), so that the quizzes don't overrun with our family schedule
* As a parent, I can include something "fun" for my children to keep them entertained and wanting to lean, so that we can spend time together where it is fun for all of us
* As a parent, I can include the right complexity of "fun" for my children, so that if they are younger it's an easier fun game, and if they are older, they can enjoy more complex games

## Acceptance Criteria:
* Given that a quiz has been created, when the host is about to start the quiz, then they can select less time per question
* Given that a quiz has been created, when the host is running the quiz, then they can skip questions
* Given that a quiz has been created, when the host is about to start the quiz, then they can select extra games or fun "side quests" to make the quiz more "fun"
* Given that there are extra games throughout the quiz, when viewing the different extra games, then they have a varied level of complexity to pick from