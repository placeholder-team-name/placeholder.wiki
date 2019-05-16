# Verification

For our verification plans, we wrote plans for aspects of our component that had complex logic. If the requirement under the component was fairly simple and not mission critical, we did not create a verification plan for it. 

## Global

## Login/Logout

* If the user’s session has expired, the user will be brought back to the login screen, without having the splash screen animation, and there will be an error message under the “Continue with Google” button saying “Your session has expired. Please sign in again.” that persists until the user tries again
 * Manual testing
    * Make sure that the when login expires, users are prompted to login again
  * Automated testing
    * Enzyme/Jest
    * Verify through jest testing that when a sessions expires the user login function prompt is called again
  * Code inspection
    * Make sure all login and logout functions are present
  * Program analysis
    * check that firebase user prop is not null when logged in and is null         when the user is logged out

* When the “Continue with Google” button is clicked on, the page will redirect to Google’s sign in page. Upon successful sign in, the user will be redirected to the application.
 * Manual Testing
	* Check to make sure that clicking the continue with Google button allows a user to sign in with their google account
 * Automated Testing
	* Jest testing to make sure login function is called whenever the continue with Google button is clicked
* Code Inspection
	* if statement that makes sure login function is called whenever the continue with Google button is pressed
*Program Analysis
	* verify that the user is no longer null after this button is pressed and the user is logged in

* If the user content downloading from the online database has hit any error, a message saying “Oops! An error occurred.” will appear where the write and preview content should appear (defined below). Under the “Oops! An error occurred.” message, there is a button that will refresh the page with the text “Refresh page”. The error message persists until the user hits the refresh button.
 * Manual Testing
	* Turn database functionality off and make sure that the refresh page button pops up until turned back on
* Automated Testing
	* Jest testing to make sure the refresh button is present and whenever pressed tries to retrieve information from the database (part of login function)
* Code Inspection
	* If statement to make sure that if database has an error downloading the app will have a function to try to download it again
* Program Analysis
	* Verify that the refresh button will continue to try to retrieve information from the database, until the firebase user prop is no longer null and contains data


## Write/Preview

* The user must be authenticated to see the write and preview page.
  * Manual testing
    * Force the page to render by hand and expect it to provide an error message and redirect the user to the sign in page.
  * Automated testing
    * Render the component in Jest/Enzyme and ensure it never renders a write component/preview component
    * Make sure it handles an error message and redirects
  * Code inspection
    * Has an if statement that explicitly checks if the user is not logged in
    * Makes sure the logic to render the Write/Preview component is outside of the appropriate loop
  * Program analysis
    * Ensure `firebase.auth().currentUser` or `currentUser` prop is not `null`

* If the user has not input anything for that day, the software will guide the user’s writing process by providing a prompt in gray text in the Write tab.
  * Manual testing
    * Reset system clock or use a browser extension that will allow us to mock the system time through integration tests
    * Test the component through multiple days of prompts to check that it has randomly chosen prompts, and works as intended
    * Make sure prompt disappears when typed content for the day, and reappears the next day.
  * Automated testing
    * Mock time and run the component through different dates.
    * Ensure same functionality as during manual testing
    * Make sure fast edits or multiple edits in a row doesn’t have unexpected behavior
  * Code inspection
    * Explicit area in the code where it checks if the user has posted that day (a function that has other stateful behavior)
    * Make sure the date can be passed as a prop down to this subcomponent
  * Program analysis
    * Make sure the date prop is used to calculate datetime rather than a `Date.now()` call within the component. This is so we can easily test it with automated tests.

* These prompts are season and time appropriate by being based on the day of month and time of day.
  * Manual testing
    * Mock date similar to previous tests and check end ranges of messages that should appear as well as middle.
  * Automated testing
    * Mock date similar to previous tests and check end ranges again, but programmatically
    * Test function that generates the messages based on the datetime works independent of rendered component. 
  * Code inspection
    * Make sure code has a function that generates the message independent of the rendered component.
    * Make sure code renders this text somehow and handles invalid input
  * Program analysis
    * Make sure the function that generates the message is called within the component in some way.

* If the user’s image is greater than 10 MB or there is an error uploading the image, an error box will appear over the write content and above the “send” button that says “Failed to upload image” along with “Image too big” 
  * Manual testing
    * Have an image > 10MB, and < 10MB
  * Automated testing
    * Enzyme/Jest
    * Filestream package with images, and V-DOM checking
    * Plug in a img blob
  * Code inspection
    * Not a ball of mud
    * Explicit if statement for 10 MB file check
  * Program analysis
    * Simple type checking (`if x === null throw new Error`)

## Recipients

- Software must allow authenticated users to add contact information containing name and email to their list of recipients under the Recipients page (accessible through the nav bars).
    - Manual testing
        - Go to the recipients tab, navigate to the new recipients tab, add a valid name and email, *get automatically redirected back to the recipients tab*, and compare new state to old state to see if there is a new recipient
    - Automated testing
        - Use Jest to call addRecipient function and compare the new recipients state to the old state while verifying that the recipient has been added.
    - Code inspection
        - Verify that the recipients tab calls the API and renders a user's current recipients, verify that the recipients tab links to the new recipients tab, and verify that the new recipients tab has an onSubmit handler that makes an API call and redirects the user back to the recipients tab
    - Program Analysis
        - Verify that the props used to pass around the new user to the various components are never null

- App will alert the user on current screen if duplicate recipients are added as well as any emails that are invalid for a recipient
    - Manual testing
        - Add a recipient (Vincent/meulen@uw.edu) once and then add it again. Verify that the user stays on the same page, an error message shows up indicating that the recipient already exists, and verify that the recipient list is the same
    - Automated testing
        - Use Jest to call the addRecipient function and compare the new recipients state to the old state while verifying that the recipient has not been added. Also use Jest to verify that the piece of state used to keep track of any errors is a non-empty string, meaning that the user will see an error on the screen
    - Code inspection
        - Open the backend code and verify that our API checks whether a recipient already exists or not before adding them to the database. Also verify that our frontend checks for errors returned by the API and does not naively assume everything went through correctly
    - Program Analysis
        - Analyze the backend and see if there is a check that retrieves the user's recipients and checks if the new recipient is already in that list
- All recipients will have a first name and email address. Last name is optional.
    - Manual testing
        - Add a recipient with a first name, email, and last name, and verify it is added correctly. Then add another recipient with a first name, email, but his time leave out the last name, and verify it is added correctly. Lastly, add a recipient with a missing first name or email and verify that the recipient is not added.
    - Automated testing
        - Perform the manual tests described above using Jests. In other words, call the addRecipient function and do state comparisons to check that both the recipient list state and error message state update accordingly
    - Code inspection
        - Open both the frontend and backend code and see if first name and email are indeed mandatory while last name is not. Again verify that there is code in place that will prevent submission on both ends if the user did not supply mandatory data
    - Program Analysis
        - Make sure that both the frontend and backend have if statements (checks) that correctly  identify the absence of mandatory information and prevent form submission as well as submission to the database

- App will alert the user on current screen if recipient is missing any required fields and will persist until user fixes issue.
    - Manual testing
        - See previous tests about mandatory information. This time execute tests in the order: incorrect new recipient, correct new recipient. Explicitly verify that our app does not redirect the user for incorrect new recipients and shows an error until the user fills out all the mandatory information. After redirect, manually navigate back to the new recipient screen and verify that the user was not only redirected but the error has also gone away
    - Automated testing
        - Use Jest to call the addRecipient function and do state comparisons to verify that the error appears and disappears correctly. Also use Jest to verify that window.location only changes after the user corrects the recipient information.
    - Code inspection
        - Open frontend code and make sure that code is present to display errors returned from the API, to clear the errors after a successful API call, and that the app will only redirect the user if it adds a recipient with correctly filled out mandatory fields
    - Program Analysis
        - Analyze program for a check that tests if the API response code was 200 and, depending on capability of the analysis tool, verify that the page redirection code is inside of that if statement

- Software must allow the user to edit recipients at any point the user wants to using by tapping on the recipient.
    - Manual testing
        - Go into a recipient detail view, click on the edit button, verify that a user can enter new information, and then verify that the recipient's information updates using the same techniques as outlined above
    - Automated testing
        - Use Jest to call the editRecipient function and verify that the state of the edit screen updates accordingly. Also verify that the state of the recipient lists tab updates accordingly using previously described tests
    - Code inspection
        - Verify that there is code to handle a click event on the edit button and that fields subsequently become editable. Verify that there is code to the send the new recipient details to the API afterwards
    - Program Analysis
        - Verify that the frontend has checks to ensure the passed around editedUser is not null and verify that the backend has checks to ensure that the objects containing user edits is not empty

## Send
- Software must allow authenticated user to send their notebook with all the data from the user’s current month as an email at any time before the end of the current month. 
  - Automated testing 
        - Use Jest to mimic sending of email and to make sure the preview is ready and is a valid HTML that can be passed to the backend. Also check if recipient list is not empty.
- Software notifies user by a push notification (or popup on startup if push notifications are disabled) when their email fails to send and will prompt them to try again.
  - Manual Testing
     - Verify that the recipient list is not empty and that all recipients have a valid email address.
     - Send email with bad recipient email and test function to notify and ensure prompting to user.
- Software must prompt as push notification (or popup on startup if push notifications are disabled) to user when the month is almost over as well when the month is over allowing the user to send the email
  - Program analysis
     - Verify that a push notification will be triggered when given a date close to the end of month.
- Software shows a preview of the email to the user and requires user to hit a confirmation button on the header bar before formally sending
  - Manual Testing
- Verify states of PreviewComponent are set and make sure a confirmation button shows after those states are set.
- The software must send a responsive output of the notebook in the email, mirroring the contents of the preview tab, to a recipient list that the user defines.
  - Manual testing
	- Send emails to backend with testing email account to verify that emails are being sent with contents aligning to the preview tab.

## Push Notifications

- Software must prompt the authenticated user to receive any and all push notifications from the application.
    - Manual testing
        - Sign in as a test user and verify that a browser modal pops up asking the user if they want to allow push notifications
    - Automated testing
        - The permissions popup is handled by the browser, making it hard to test automatically. We can however test if the requestPushPermissions function is called when any of the page components mount
    - Code inspection
        - Open our frontend code and look at the useEffect() method of our Page wrapper to verify that we execute a function that will trigger the browser to ask for push notification permission
    - Program Analysis
        - Ensure that the push notification permission code will not execute for non-authenticated users

- The software will still allow usage of the application without push notifications, but will notify the user to enable them on startup.
    - Manual testing
        - Click "Deny" when the push notification permission modal pops up and verify that the user can still use the app. Verify that somewhere in the UI we prompt the user to enable push notifications regardless
    - Automated testing
        - Use Jest to call a function that mimics a denial of push notification permissions and then verify that our DOM tree has a piece of UI that prompts the user to enable push notifications
    - Code inspection
        - Open the frontend code and see if there is code present to prompt (not necessarily with a notification) the user to enable push notifications if we know they have denied our request in the past
    - Program Analysis
        - Analyze our program for a check that tests whether the user has disabled push notifications and verify that a block of UI code executes if that is the case

# For all of the requirements, how will your verifications be integrated into your process? Will you run automated tests after every build? Before every commit? When will you conduct inspections and who will be involved?

For testing, we will be running a Jest/Enzyme test and using TravisCI for Continuous Integration on every commit. We will work on different branches for each large feature and ensure the build is working and has tests before we merge it to a master/deployment branch.
