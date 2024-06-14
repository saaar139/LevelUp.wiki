
## Test Cases

| Test ID | Test Description                            | Pre Condition                      | Test Steps                                                                 | Test Data (inputs)              | Expected Result                                                          | Actual Results | Pass/Fail |
|---------|---------------------------------------------|------------------------------------|---------------------------------------------------------------------------|---------------------------------|--------------------------------------------------------------------------|----------------|-----------|
| TST001  | Verify Play Against AI                      | App is installed and running       | 1. Navigate to Play Against AI mode. 2. Select a difficulty level. 3. Start a game and make moves. | Difficulty Level                 | AI responds appropriately according to the selected difficulty           |                |           |
| TST002  | Verify Online Multiplayer                   | App is installed, user is logged in| 1. Navigate to Online Multiplayer mode. 2. Invite a friend or join a random game. 3. Start a game and make moves. | User credentials                 | Both players can make moves in real-time without interruptions          |                |           |
| TST003  | Verify Customizable Themes                  | App is installed and running       | 1. Navigate to Settings menu. 2. Change the chessboard and piece theme. 3. Start a new game. | Theme selection                  | The new theme is applied to the chessboard and pieces                    |                |           |
| TST004  | Verify Multi-Language Support               | App is installed and running       | 1. Navigate to Settings menu. 2. Change the language setting. 3. Restart the app. | Language selection               | The app displays text in the selected language                           |                |           |
| TST005  | Verify Tutorial Content                        | App is installed and running ,user is logged in       | 1. Navigate to Tutorial Content. 2. Select a tutorial. 3. Follow the tutorial steps. | Tutorial selection               | The tutorial provides clear instructions and interactive elements        |                |           |
| TST006  | Verify Game History                         | App is installed and running ,user is logged in      | 1. Navigate to Game History section. 2. Select a past game. 3. Review the game moves. | Past game selection              | The past game is displayed with all moves and analysis options           |                |           |
| TST007  | Verify Network Connectivity                 | App is installed and running       | 1. Start an online multiplayer game. 2. Disconnect the network. 3. Attempt to continue the game. | Network status                   | The app displays a network error message and attempts to reconnect       |                |           |
| TST008  | Verify Performance Under Load               | App is installed and running       | 1. Simulate multiple online multiplayer games running simultaneously. 2. Monitor the app's responsiveness and stability. | Simulated load conditions        | The app remains responsive and stable                                     |                |           |
| TST009  | Verify Compatibility with Different Devices | App is installed on multiple devices| 1. Install the app on various devices and OS versions. 2. Perform basic functionality tests on each device. | Different devices and OS versions| The app functions correctly on all tested devices and OS versions        |                |           |
| TST010  | Verify Update and Regression                | Previous app version is installed and functional| 1. Update the app to the latest version. 2. Perform regression tests on all features. | Updated app version              | All features work as expected after the update                           |                |           |
| TST011  | Verify Admin Permissions                    | Signed in as admin                 | 1. Attempt to access admin-only features. 2. Perform actions like user management, game moderation. | Admin credentials                | Admin-only features are accessible and functional                        |                |           |
| TST012  | Verify Friend Invitation                    | User is logged in                  | 1. Navigate to Online Multiplayer mode. 2. Send a game invitation to a friend. 3. Friend accepts the invitation. | Friend’s username or ID          | Invitation is sent and friend can join the game successfully              |                |           |

## Test Schedule
| Activity                    | Start Date | End Date   | Responsibility      |
|-----------------------------|------------|------------|---------------------|
| Test Planning               | 2024-06-17 | 2024-06-21 | QA Lead             |
| Test Case Development       | 2024-06-24 | 2024-06-28 | QA Team             |
| Test Environment Setup      | 2024-06-24 | 2024-06-25 | DevOps Team         |
| Functional Testing          | 2024-06-26 | 2024-07-03 | QA Team             |
| Usability Testing           | 2024-07-04 | 2024-07-06 | UX Team             |
| Performance Testing         | 2024-07-07 | 2024-07-08 | QA Team             |
| Compatibility Testing       | 2024-07-09 | 2024-07-10 | QA Team             |
| Regression Testing          | 2024-07-11 | 2024-07-12 | QA Team             |
| Test Review and Sign-Off    | 2024-07-15 | 2024-07-16 | QA Lead, Project Manager |

## Responsibilities
- **QA Lead:** Oversees the test planning and execution.
- **QA Team:** Develops test cases, executes tests, and reports bugs.
- **DevOps Team:** Sets up and maintains test environments.
- **UX Team:** Conducts usability testing.

## Risk-Based Testing Prioritization
- **High Risk:** Play Against AI, Online Multiplayer, Network Connectivity, Performance Under Load.
- **Medium Risk:** Customizable Themes, Game History, Compatibility with Different Devices, Update and Regression.
- **Low Risk:** Multi-Language Support, Tutorial Mode.

## Tools, Budget, and Resources
- **Tools:** Flutter, Firebase (for backend services), Device emulators (Android Studio, Xcode), Bug tracking software (JIRA).
- **Budget:** Estimated based on required tools and team hours.
- **Resources:** QA Lead, QA Team, DevOps Team, UX Team, necessary hardware for testing.

## Review and Approval
- The test plan will be reviewed by the QA Lead, Project Manager, and Development Lead.
- Approval will be granted after ensuring all test cases align with project requirements and risks are adequately addressed.

This test plan aims to ensure the quality and reliability of the Jerusalem Chess App by covering key features and addressing potential risks effectively.
