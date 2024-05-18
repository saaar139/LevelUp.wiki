## Sign Up Use Case

| **Use Case**        | **Sign Up** |
|---------------------|-------------|
| **Brief Description** | The "Sign Up" use case allows a new user to create an account in the Shah2Range chess application. The user provides necessary information, which the system verifies, allowing them to start using the application. |
| **Actors**          | Player      |
| **Preconditions**   | The user has access to the Shah2Range application. <br> The user has a valid email address. |
| **Basic Flow**      | 1. The user navigates to the "Sign Up" page. <br> 2. The user enters their information, including a valid email address and a password. <br> 3. The system verifies that all required fields are filled and valid. <br> 4. The system sends a verification email to the provided email address. <br> 5. The user clicks the verification link in the email. <br> 6. The system confirms the email verification and creates the new user account. <br> 7. The user is directed to the main page of the application, logged in as a new user. |
| **Alternate Flows** | **A1: User enters an email already associated with an existing account.** <br> 1. The system displays an error message indicating the email is already in use. <br> 2. The user is prompted to use a different email or recover the existing account. |
| **Exception Flows** | **E1: User fails to receive the verification email.** <br> 1. The user can request the system to resend the verification email. <br><br> **E2: User enters invalid data (e.g., invalid email format, weak password).** <br> 1. The system displays an error message specifying the invalid input. <br> 2. The user corrects the input and resubmits the form. |
| **Post Conditions** | 1. The user's email is verified. <br> 2. A new user account is created in the system. <br> 3. The user is logged in and directed to the main page of the application. |

## Log In Use Case

| **Use Case**        | **Log In** |
|---------------------|-------------|
| **Brief Description** | The "Log In" use case allows an existing user to access their account in the Shah2Range chess application by providing their email and password. |
| **Actors**          | Player      |
| **Preconditions**   | The user has an existing account. <br> The user knows their login credentials. |
| **Basic Flow**      | 1. The user navigates to the "Log In" page. <br> 2. The user enters their email and password. <br> 3. The system verifies the entered credentials. <br> 4. If the credentials are correct, the user is logged in and directed to the main page. |
| **Alternate Flows** | **A1: User enters incorrect credentials.** <br> 1. The system displays an error message indicating the login attempt failed. <br> 2. The user is prompted to re-enter their credentials or recover their password. |
| **Exception Flows** | **E1: User forgets their password.** <br> 1. The user clicks the "Forgot Password" link. <br> 2. The system prompts the user to enter their email to receive a password reset link. <br><br> **E2: System is unable to connect to the database.** <br> 1. The system displays an error message indicating a technical issue. <br> 2. The user is advised to try again later. |
| **Post Conditions** | 1. The user is logged into their account. <br> 2. The user is directed to the main page of the application. |


## Play Use Case

| **Use Case**        | **Play Game** |
|---------------------|-------------|
| **Brief Description** | The "Play Game" use case allows the user to start a chess game. The user can choose to play online, against a friend, against the computer, or offline. |
| **Actors**          | Player      |
| **Preconditions**   | The user is logged into their account. <br> The user has a stable internet connection (for online games). |
| **Basic Flow**      | 1. The user selects the "Play" option from the main menu. <br> 2. The user chooses a game mode: Play Online, Play vs Friend, Play vs Computer, or Play Offline. <br> 3. The system initiates the selected game mode. <br> 4. The user starts playing the chess game. |
| **Alternate Flows** | **A1: User selects "Play vs Friend."** <br> 1. The user enters the friend's username or email. <br> 2. The system sends an invitation to the friend. <br> 3. Once the friend accepts, the game starts. |
| **Exception Flows** | **E1: User loses internet connection during an online game.** <br> 1. The system attempts to reconnect. <br> 2. If unable to reconnect, the game is paused or ended based on predefined rules. |
| **Post Conditions** | 1. The chess game starts in the selected mode. <br> 2. The game progresses until completion or user exits. |


## Access Tutorials Use Case

| **Use Case**        | **Access Tutorials** |
|---------------------|-------------|
| **Brief Description** | The "Access Tutorials" use case allows the user to view educational content, such as videos and strategies, to improve their chess skills. |
| **Actors**          | Player      |
| **Preconditions**   | The user is logged into their account. |
| **Basic Flow**      | 1. The user selects the "Access Tutorials" option from the main menu. <br> 2. The system displays a list of available tutorials. <br> 3. The user selects a tutorial to view. <br> 4. The system displays the selected tutorial. |
| **Alternate Flows** | **A1: User searches for a specific tutorial.** <br> 1. The user enters keywords into the search bar. <br> 2. The system displays search results matching the keywords. <br> 3. The user selects a tutorial from the search results. |
| **Exception Flows** | **E1: Tutorial fails to load.** <br> 1. The system displays an error message. <br> 2. The user is prompted to try loading the tutorial again. |
| **Post Conditions** | 1. The user views the selected tutorial. <br> 2. The user's progress is tracked and saved. |


## View Game Analysis Use Case

| **Use Case**        | **View Game Analysis** |
|---------------------|-------------|
| **Brief Description** | The "View Game Analysis" use case allows a user to analyze a completed chess game. The user can review moves, see suggested improvements, and understand strategic insights provided by the system. |
| **Actors**          | Player, Admin |
| **Preconditions**   | The user is logged into their account. <br> The user has completed at least one game to analyze. |
| **Basic Flow**      | 1. The user selects the "View Game Analysis" option from the main menu. <br> 2. The system displays a list of the user's completed games. <br> 3. The user selects a game to analyze. <br> 4. The system retrieves the game data and displays the move-by-move analysis. <br> 5. The user can navigate through each move, viewing suggested improvements and strategic insights. <br> 6. The user can save or export the analysis for future reference. |
| **Alternate Flows** | **A1: User searches for a specific game by date or opponent.** <br> 1. The user enters search criteria. <br> 2. The system filters the list of completed games based on the criteria. <br> 3. The user selects a game from the filtered list. |
| **Exception Flows** | **E1: The system cannot retrieve the game data.** <br> 1. The system displays an error message indicating the retrieval issue. <br> 2. The user can try to refresh the page or select another game. |
| **Post Conditions** | 1. The user views the detailed analysis of the selected game. <br> 2. The user's understanding of the game is enhanced through the provided insights. <br> 3. Any saved or exported analysis is stored for future reference. |


## Accesses Player Mangment  Use Case

| **Use Case**        | **Manage Players** |
|---------------------|-------------|
| **Brief Description** | The "Manage Players" use case allows an admin to add or delete player accounts in the Shah2Range chess application. |
| **Actors**          | Admin      |
| **Preconditions**   | The admin is logged into their account with appropriate permissions. |
| **Basic Flow**      | 1. The admin selects the "Manage Players" option from the main menu. <br> **To add a player:** <br> 2. The admin selects "Add Player." <br> 3. The admin enters the player's details. <br> 4. The system verifies the information and creates the player account. <br> **To delete a player:** <br> 5. The admin selects "Delete Player." <br> 6. The admin selects the player to delete. <br> 7. The system verifies the selection and deletes the player account. |
| **Alternate Flows** | **A1: Admin enters incorrect player details while adding a player.** <br> 1. The system displays an error message indicating the issue. <br> 2. The admin corrects the details and resubmits. |
| **Exception Flows** | **E1: Admin attempts to delete a player that does not exist.** <br> 1. The system displays an error message indicating the player cannot be found. <br> 2. The admin verifies the player details and tries again. |
| **Post Conditions** | 1. The player account is added or deleted. <br> 2. The player list is updated accordingly. |

