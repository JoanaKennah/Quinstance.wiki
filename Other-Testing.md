# WCAG/Accessibility (testing through WAVE)
**Colour Changes:**
* Pale green from the wireframes to a darker green to pass contrast issues with white. (login, signup)
* From dark pink to black for deleting an answer option for clearer viewing as it's a small part of the screen. (add_question)
* From the original mid-pink (#e63973) to a darker pink (#d33469) to pass contrast issues with white text on it.

**Checkboxes:**
* Checkboxes to radio buttons as radio buttons are for one choice only, and checkboxes are for multiple-choice. As we can have only one correct answer, radio buttons worked best for wcag, in particular screen-readers. (add_question)

**Viewing Pages:**
* When side-window, this was the only file that had issues. The csv-container overlapped awkwardly and the "add a question" button looped on itself. (view_quiz_questions)

**Alt Text:**
* For the logo, the potions, the doors and the ghosts so that screen-readers have an understanding of what the image represents. 

**Keyboard-Only:**
* Added tabindex for quizzes and questions so they can be reached via tab button, for keyboard-only users. (view_quizzes, view_quiz_questions)
* Added tabindex for minigame options and info-icons, especially so that the information appears above the info-icons using the tab button, for keyboard-only users. (create_lobby)
* Added tabindex and choices for how-to-select for the "Choose File" button. Can be accessed by tab+enter or tab+space. (view_quiz_questions)
* Added tabindex for any usernames that appear on the screen for selection (manage_participants)

**"Empty Button" Gone:**
* If there was less than 4 answer options, the empty spaces were seen as "empty buttons", so removed that by stating it as a non-display and make it disabled, just in case. (playing_question_client)

# Playwright
**Testing:**
* **Dashboards:** AuthRoutes needed one context - checks teacher or student credential, validates it, and redirects correctly.
* **Lobby:** Needed 2 concurrent contexts (for a host to make a lobby and a client to join it).
* **Managing Participants:** Similar to the lobby tests, but when testing mid-game (kicking a player mid-way through a quiz), we ran into the same issues mentioned in the Issues section (second bullet point).
* **Clients Quitting Quiz:** Similar for mid-game managing participants (mentioned above). To check clients could successfully quit via the button in the navbar.
* **Game Flow:** Needed 1 large test that could test the flow and forms from login all the way to end-game screens for host and client. 2 separate contexts throughout, 1 for the host and 1 for the client.

**Issues:**
* Webkit browsers would autofill and delete form fields, which broke tests. This was fixed by using pressSequentially and waitForLoad.
* Timings with websockets, as Playwright presses buttons and fills forms instantly, which can desync client and host if there is even a minor websocket delay (since most of the these poll every 500ms). This was fixed with waitForURL checks, and toBeVisible requirements, to assure that pages are loaded and populated with accessible data for clients before the host attempts to move on.