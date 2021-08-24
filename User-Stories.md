***Replace default README File***

**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project.

**Acceptance Criteria**
- [ ] Readme located at the root of your project hasbeen updated with info from the wiki. See https://github.com/adamLovettApps/JamOut/blob/main/README.mdfor an example.

***

***Replace default favicon File***

**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs.

**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. Seehttps://www.favicon-generator.org/for a simple favicon generator

***

***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.

**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku

***

***Create About Links on the Home Page***

**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.

**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

***

***Sign Up Functionality***

**User Story**
As a User, I want to create an account so I can use the website.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form modal.
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page(determined by the developer)
- [ ] The user has some indication that the user is now logged in.

***

***Login Functionality***

**User Story**
As a User, I want to login with my previously created account so I can use the website.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form modal.
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
- [ ] A message is displayed to the user indicating that the user has successfully logged in(optional)
- [ ] The user is redirected to an appropriate page(determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar.

***

***Error handling Complete***

**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application.

**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid.
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

***

***Logout Functionality Complete***

**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in
- [ ] The logged out user can log in with a separate account without issue.

***

***Demo Login Functionality Complete***

**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (onlywhen logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
- [ ] The user is redirected as if they successfully completed the Log In form..

***

***Auth Styling Complete***

**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided.
 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes.

**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.

***

***Create Questions***

**User Story**
As a User, I would like to be able to ask the AskPeeps community questions so that I can later receive responses.

**Acceptance Criteria**
- [ ] The user can open their questions tab
- [ ] The user can write a question
- [ ] The user can submit their question

***Edit Questions***

**User Story**
As a User, I would like to be able to edit my question so that if I make a mistake or would like to add to or redact from my question I can.

**Acceptance Criteria**
- [ ] the user can click an edit button
- [ ] the user can see the old text
- [ ] the user can alter the text
- [ ] the user can submit the altered text
- [ ] the user can cancel the edit

***Read Questions***

**User Story**
As a User, I would like to be able to see a question feed on the main page, so that I may see other user's questions.

**Acceptance Criteria**
- [ ] the user can view questions in a scroll feed

***Delete Questions***

**User Story**
As a User, I would like to be able to delete my question, so that the question no longer populates the questions feed.

**Acceptance Criteria**
- [ ] the user can click a delete button
- [ ] the user will be prompted to confirm
- [ ] the question will no longer exist

***Mark as Answered, Questions***

**User Story**
As aa User, I would like to be able to mark a question as answered, so that I can keep track of questions that are answered to my liking, and those that have not yet been answered to my liking.

**Acceptance Criteria**
- [ ] the user will have an answered button
- [ ] the users question will change status

***

***Create Responses***

**User Story**
As a User, I would like to respond to other peoples questions, so that I may share my input and opinion.

**Acceptance Criteria**
- [ ] the user will click a respond button
- [ ] the user will add a response
- [ ] the user will submit their response
- [ ] the user can cancel their response

***Edit Responses***

**User Story**
As a User, I would like to be able to edit my response, so that if I make a mistake or would like to add to or redact from my response I can.

**Acceptance Criteria**
- [ ] the user can click an edit button
- [ ] the user can see the old text
- [ ] the user can alter the text
- [ ] the user can submit the altered text
- [ ] the user can cancel the edit

***Read Responses***

**User Story**
As a User, I would like to be able to see a response feed on each question on the main page, so that I may see other user's responses.

**Acceptance Criteria**
- [ ] the user can view responses in a scroll feed

***Delete Responses***

**User Story**
As a User, I would like to be able to delete my response, so that the response no longer populates the responses feed on a question.

**Acceptance Criteria**
- [ ] the user can click a delete button
- [ ] the user will be prompted to confirm
- [ ] the response will no longer exist

***

# Bonus User Stories

***Search***

**User Story**
As a User, I would like to be able to search for other questions, so that I may find answers to a question I may have.

**Acceptance Criteria**
- [ ] the user can type in a search bar
- [ ] the user will see questions related to the search

***

***Add Flags***

**User Story**
As a User, I would like to be able to flag questions and responses, so that I may mark content as inappropriate or inaccurate.

**Acceptance Criteria**
- [ ] the user will click a flag button
- [ ] the user will choose between inaccurate or inappropriate
- [ ] the user will see that content as flagged

***Read Flags***

**User Story**
As a User, I would like to be able to see flagged content, so that I may be aware of validity or decency

**Acceptance Criteria**
- [ ] the user can see that a question/response is flagged


***Remove Flags***

**User Story**
As a User, I would like to be able to remove my flag, so that if I make a mistake or change my mind I can remove my flag.

**Acceptance Criteria**
- [ ] the user will click the flag button
- [ ] the user will be prompted to confirm

***

***Add Votes***

**User Story**
As a User, I would like to be able to Yes vote or No vote a question or response, so that I may add to or detract from the popularity of the content.

**Acceptance Criteria**
- [ ] the user can click a yes vote
- [ ] the user can click a no vote

***Read Votes***

**User Story**
As a User, I would like to be able to see the popularity of a question or response, so that I may know how many people have seen the content and responded to that content.

**Acceptance Criteria**
- [ ] the user will see the number of yes votes
- [ ) the user will see the number of no votes

***Remove Votes***

**User Story**
As a User, I would like to be able to remove my vote, so that if I made a mistake or no longer feel one way or the other about the content I can remove my vote.

**Acceptance Criteria**
- [ ] the user can click the vote
- [ ] the users vote disappears

***

***Add Tags***

**User Story**
As a User, I would like to be able to add tags to questions, so that I can others may more easily search certain categories of questions.

**Acceptance Criteria**
- [ ] the user can click the tag button
- [ ] the user can add a tag word
- [ ] the user can submit their tag
- [ ] the user can add multiple tags
- [ ] the user can confirm the tag submission

***Read Tags***

**User Story**
As a User, I would like to be able to search questions by tags, so that I may more easily find categorical content.

**Acceptance Criteria**
- [ ] the user can search a tag
- [ ) the user will see questions pertaining to that tag

***Remove Tags***

**User Story**
As a User, I would like to be able to remove my tag(s), so that if I make a mistake I can correct it.

**Acceptance Criteria**
- [ ] the user can click on a question's tags
- [ ] the user can remove a tag
- [ ] the tag will disapeare unless another user had added the same tag

***

Other User Stoires to come.


