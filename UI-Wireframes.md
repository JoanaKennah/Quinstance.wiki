**[Note: This section mentions WCAG. To see what we used to ensure WCAG Success Criteria was met, see [Other Testing (WCAG and Playwright)](https://github.com/JoanaKennah/Group-Project/wiki/Other-Testing)**

# Sprint #1: A user can log in/sign up
## PDF showing these Wireframe designs: [Wireframes for Sprint #1](https://github.com/user-attachments/files/27497533/Wireframes.for.Sprint.1.pdf)
PDF to see all Wireframes for Sprint #1 (before and after), including design choices, colours, how each page is related with notes, etc.
## Pages:
- Welcome
- Log In
- Sign Up
- Student/Teacher Dashboards

## First Design
### How each page is connected with Implementation details
<img width="1325" height="746" alt="image" src="https://github.com/user-attachments/assets/d9212519-9984-4f2e-a4a1-9641b88e1a6b" />

### Colour decisions
<img width="1328" height="745" alt="image" src="https://github.com/user-attachments/assets/a2cae602-af38-4fed-b62b-55aa5c6b8325" />

### Comments
When originally designing the wireframes, Ethan used pastel colours as placeholders - to show the team some ideas of what the first Sprint could look like. During our research, we realised that some Quiz hosting websites like Kahoot are very overwhelming, with lots of pop-ups and vibrant colours, which are not appropriate for an educational setting, especially if teachers have younger students. So, as a team, we decided to stick with these pastel colours.

## WCAG Changes
Due to WCAG standards, the colours we initially wanted to use would violate WCAG Success Criterion 1.4.3. So to ensure our website is accessible to all users, we changed all colours so that the contrast between foreground and background was at least 4.5:1 where required. These can be viewed in the PDF

### Before: white text on light orange background had a colour contrast of 1.52:1.
<img width="1908" height="573" alt="image" src="https://github.com/user-attachments/assets/225fbce6-0e61-4844-882f-77a5e5f66f87" />

### After:
<img width="1901" height="573" alt="image" src="https://github.com/user-attachments/assets/1c9036b9-40a0-4cda-86c4-42857aa62468" />

## Feedback Changes
Following Amy's advice from our Product Meetings and feedback from our UX Testing, these changes were made during various stages of development:
* Added a gradient to the Welcome page for a more lively introduction to our system/project rather than a bland white background. [[Meeting Notes]](https://github.com/JoanaKennah/Group-Project/wiki/Meeting-Notes#meeting-85-product-owner-meeting-2)
* Added an eye icon to allow users to uncensor their passwords before submission in Log In page [[Summary of Pilot Study #1]](https://github.com/JoanaKennah/Group-Project/wiki/Human-Integration-Testing-%28Pilot-Studies%29/_edit#sign-up-page)

## Final Result
<img width="1328" height="747" alt="image" src="https://github.com/user-attachments/assets/8f3744c1-2b19-46a1-8ed8-f23f58ce5d89" />
<img width="1331" height="744" alt="image" src="https://github.com/user-attachments/assets/af786ccf-216f-4cef-afa8-30edada8a79c" />


# Sprint #2: A user can create, play, and view a quiz/quizzes
## PDF showing these Wireframe designs: [Wireframes for Sprint #2](https://github.com/user-attachments/files/27516441/Wireframes.for.Sprint.2.pdf)
PDF to see all Wireframes for Sprint #2 (before and after), including design choices, colours, how each page is related with notes, etc.

## Pages:
### Creating a Quiz:
- Create a Quiz 
- Add Question
- Quiz Created
### Playing a Quiz:
- View Quiz
- View Quizzes
- Show Question (Host)
- Show Question (Client)
- Show Correct Answer (Host)
- Show Correct Answer (Client)
- Show Position
- Client Position
### View Quiz/Quizzes:
- View Quizzes
- View Quiz

## First Design
### How each page is connected with Implementation details
<img width="1330" height="749" alt="image" src="https://github.com/user-attachments/assets/1e12795f-ea89-45df-9adb-86bb345a21f4" />
<img width="1327" height="747" alt="image" src="https://github.com/user-attachments/assets/c0339e72-9b04-4009-a0fa-ef3713298e3e" />
<img width="1326" height="746" alt="image" src="https://github.com/user-attachments/assets/f6d37442-80fd-4ca2-a230-4938b5d5e822" />
<img width="1331" height="745" alt="image" src="https://github.com/user-attachments/assets/4a47ebec-94eb-48e2-9a9f-a9be9cd734e2" />

## WCAG Changes
Due to WCAG standards, the colours we initially wanted to use would violate WCAG Success Criterion 1.4.3. So to ensure our website is accessible to all users, we changed all colours so that the contrast between foreground and background was at least 4.5:1 where required. This was also required for the colour of buttons when hovered over. These colour changes can be viewed in the PDF but here is an example, as this is a common theme now with most of the Wireframes.

### Before:
<img width="1166" height="643" alt="image" src="https://github.com/user-attachments/assets/f8af43f8-b786-46a0-bef1-41dbd15c26d7" />

### After:
<img width="1555" height="650" alt="image" src="https://github.com/user-attachments/assets/48498fe6-8d0c-4fbd-9a89-bd4a369e32ac" />

## Changes made during Development
<img width="1330" height="746" alt="image" src="https://github.com/user-attachments/assets/a684bed0-3c33-4c15-8f64-714842d5d295" />
<img width="1332" height="747" alt="image" src="https://github.com/user-attachments/assets/3423f4ac-ea3a-4ecd-b6f8-627f24ad5d7a" />
<img width="1328" height="746" alt="image" src="https://github.com/user-attachments/assets/ea5ba550-3437-4e0e-accc-ea3529a2a781" />
<img width="1328" height="746" alt="image" src="https://github.com/user-attachments/assets/bbb18945-f835-45d2-980a-d1384a1b576d" />
<img width="1330" height="747" alt="image" src="https://github.com/user-attachments/assets/9fc80478-02fd-498b-bdc3-b9451632b4ba" />
<img width="1325" height="742" alt="image" src="https://github.com/user-attachments/assets/7a887648-58fb-4351-bedb-9b77e9e9105b" />

**Note:** For pages Show Correct Answer (Host) and Show Correct Answer (Client), the only two things changed were the colours due to WCAG contrast errors (see above) and adding a 'Quit' button in the top left corner. This allows users to leave at any time


# Sprint #3: A user can create/join a lobby
## PDF showing these Wireframe designs: [Wireframes for Sprint #3](https://github.com/user-attachments/files/27511360/Wireframes.for.Sprint.3.pdf)
PDF to see all Wireframes for Sprint #3 (before and after), including design choices, colours, how each page is related with notes, etc.
## Pages:
- Create a Lobby
- Lobby (Server)
- Enter Lobby Room Code
- Lobby Confirmation (Client)

## First Design
### How each page is connected with Implementation details
<img width="1326" height="744" alt="image" src="https://github.com/user-attachments/assets/0d1b10dd-4269-466a-8b4b-785c8d2d0f99" />

## Colour decisions
* Colours for the Basic theme for these wireframes are based off of Colours discussed in Sprint #2

## Changes made during Development
**Note**: No changes were made to Lobby Confirmation other than colour changes, which you can see throughout below.
<img width="1326" height="745" alt="image" src="https://github.com/user-attachments/assets/c12259bb-b628-4bae-b6a2-a868a9381a58" />
<img width="1328" height="744" alt="image" src="https://github.com/user-attachments/assets/78a92bd8-c9aa-49a7-9151-ccaed8d9f641" />
<img width="1331" height="746" alt="image" src="https://github.com/user-attachments/assets/52600abd-1fe6-4c30-9c2b-6aec00760757" />

## WCAG Changes
Due to WCAG standards, the colours we initially wanted to use would violate WCAG Success Criterion 1.4.3. So to ensure our website is accessible to all users, we changed all colours so that the contrast between foreground and background was at least 4.5:1 where required. This was also required for the colour of buttons when hovered over. These colour changes can be viewed in the PDF but here is an example, as this is a common theme now with most of the Wireframes.


# Sprint #4:
## PDF showing these Wireframe designs: [Wireframes for Sprint #4](https://github.com/user-attachments/files/27516423/Wireframes.for.Sprint.4.pdf)
PDF to see all Wireframes for Sprint #4 before implementation, including design choices, colours, how each page is related with notes, etc.
**NOTE:** Due to how many wireframes there are and the small number of changes made during implementation to the designs, some examples will be shown but everything will be summarised.
## Pages
### Pages that appear in all 4 Minigames
- Safe (Client)
- Could become Ghost (Client)
- Became Ghost (Client)
### Maths Minigame
- Maths Start (Server)
- Maths Server View
- Maths Question (Client)
- Incorrect Answer (Client, Stunned)
- Maths End (Server)
### Potions Minigame
- Potions Start (Server)
- Potions Picked (Server)
- Select Potion (Client)
- Potions End (Server)
### Rooms Minigame
- Room Start (Server)
- Show Doors (Server)
- Select Door (Client)
- Everyone Safe (Server)
- Ghost Door (Server)
### Words Minigame
- Words Start (Server)
- Show Letter Grid (Server)
- Enter Word (Client)
- Submitted Word (Client)
- Shortest Words (Server)
### Extra
- Leaderboard with Spooky theme

## First Designs
### How each page is connected with Implementation details
<img width="1331" height="749" alt="image" src="https://github.com/user-attachments/assets/170a8b09-faa1-4ddc-b7d6-54cd8c2d6173" />
<img width="1328" height="751" alt="image" src="https://github.com/user-attachments/assets/4f16717b-1956-476a-9662-455e945c6782" />
<img width="1326" height="745" alt="image" src="https://github.com/user-attachments/assets/f8568aba-50cb-4486-b24e-d2b4459d0f0f" />
<img width="1327" height="743" alt="image" src="https://github.com/user-attachments/assets/bb416c5f-147e-4ccc-b9ef-03391658b34c" />

## Colour decisions
* Decided in this Sprint to allow users to create a new theme for the lobby - Spooky theme!  
  * Main colours: #F77A6D (Pre WCAG edit) -> #2DC84D and #171717 -> #000000
* On Basic theme, colours for these wireframes are based off of Colours discussed in Sprint #2

## Changes made during Development
Throughout development, minigames stayed looking very similar to their wireframes. There were some small changes made that didn't really warant a graphic being made for each change. These include:
* Changed the ghost and door graphics to be a SVG vector found from [svgrepo.com](https://www.svgrepo.com/)
* Added 'Quit' button in top left corner for Clients
* For each minigame, most text is the 
* Removed numbers next to Usernames in Maths minigame due to it taking up too much space with lots of players
* Added descriptions for each minigame based off of feedback from Amy [[Meeting 10]](https://github.com/JoanaKennah/Group-Project/wiki/Meeting-Notes#meeting-10-product-owner-meeting-3-and-general-meeting)
* Changed how Ghost players were designed -> ghost players now do not gain points when they are ghosts BUT can be revived if they get a question right.

## Examples of Changes
### Before: Ghost Door (Rooms)
<img width="1165" height="638" alt="image" src="https://github.com/user-attachments/assets/e0a0e37b-6183-4e7c-9917-b4021fab97fe" />
### After: Ghost Door (Rooms)
<img width="1600" height="640" alt="image" src="https://github.com/user-attachments/assets/6a9fecab-73b1-44a3-9d8b-b34a70660162" />
### Before: Could become Ghost
<img width="1162" height="639" alt="image" src="https://github.com/user-attachments/assets/1ae97f7a-8219-4d3e-afa4-b81dbba5b3bc" />
### After: Could become Ghost
<img width="1449" height="675" alt="image" src="https://github.com/user-attachments/assets/626bc130-1f79-48af-8816-8162965ddf22" />

# Sprint #5: A user can learn how to play, add settings for a lobby, and avoid system breaks with an error page
## PDF showing these Wireframe designs: [Wireframes for Sprint #5](https://github.com/user-attachments/files/27506935/Wireframes.for.Sprint.5.pdf)
PDF to see all Wireframes for Sprint #5 (before and after), including design choices, colours, how each page is related with notes, etc.
## Pages:
- Lobby Settings
- View Statistics
- Manage Participants
- Kicked
- How to Play
- Error

## First Design
### How each page is connected with Implementation details
<img width="1330" height="745" alt="image" src="https://github.com/user-attachments/assets/84f0aee0-8b15-42fe-a4b2-0b60095f3f71" />

## Colour decisions
* Colours for the Basic theme for these wireframes are based off of Colours discussed in Sprint #2
* Colours for the Spooky theme for these wireframes are based off of Colours discussed in Sprint #4

## Changes made during Development
**Note**: No changes were made to Kicked, How to Play or Error Page design
<img width="1292" height="727" alt="image" src="https://github.com/user-attachments/assets/2fb121bb-60f9-4d46-9231-90177f0c05ca" />
<img width="1329" height="748" alt="image" src="https://github.com/user-attachments/assets/d7b9a1c3-032a-422f-b372-f63979fff1b5" />
<img width="1330" height="746" alt="image" src="https://github.com/user-attachments/assets/45ff237c-eef6-493b-b8df-87c571fb6129" />