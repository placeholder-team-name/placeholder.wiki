# Front end

The front end of the software will handle the views that the user interacts with. We will be outlining the functions, state, props, and connections, in the context of a React application.

## Authentication

### State

| Name                 | Type      | Description                                                                           |
| -------------------- | --------- | ------------------------------------------------------------------------------------- |
| `userAuthentication` | `boolean` | This is used to track whether the user is logged in with Google Authentication or not |

### Props

| Name   | Type            | Description            |
| ------ | --------------- | ---------------------- |
| `user` | `Firebase.User` | Current logged in user |

### Functionality

| Name           | Parameters | Return    | Behavior                                                                                                         |
| -------------- | ---------- | --------- | ---------------------------------------------------------------------------------------------------------------- |
| `loginUser()`  | `None`     | `boolean` | Logs the User into the application using firebase/Google Authentication. Returns true/false upon login success   |
| `logoutUser()` | `None`     | `boolean` | Logs the User out of the application using firebase/Google Authentication. Returns true/false upon login success |

### Connections

#### Outputs

`props.user` - Sent down to WriteAndPreviewComponent to be used for seeing which user is logged in and tracking any preferences

## WriteAndPreviewComponent

WriteAndPreview is a page that contains all the components allowing the user to write and preview their notebook. It renders the Write component and Preview component.

### State

| Name                  | Type                                                            | Description                                                               |
| --------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `userNotebookContent` | `NotebookContent` (whatever React-Draft-WYSIWYG’s data type is) | The user’s notebook content as data from the React-Draft-WYSIWYG library. |

### Props

| Name   | Type            | Description            |
| ------ | --------------- | ---------------------- |
| `user` | `Firebase.User` | Current logged in user |

### Functionality

| Name                       | Parameters        | Return | Behavior                                                                                                                                    |
| -------------------------- | ----------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `setUserNotebookContent()` | `NotebookContent` | None   | Sets the user’s notebook content to the provided data. This is designed to be a function passed down to a child component to lift up state. |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id.

#### Outputs

`props.user` - Sent down to WriteComponent to be used for saving.

`setUserNotebookContent()` - Sent down to WriteComponent to be used as a callback function to lift up state.

`state.userNotebookContent` - Sent down to WriteComponent and PreviewComponent to be used to display the user’s notebook.

`WriteComponent` is rendered.

`PreviewComponent` is rendered.

## WriteComponent

The Write component is a page that contains all the components allowing the user to write their notebook. It is powered by [React-Draft-WYSIWYG](https://www.npmjs.com/package/react-draft-wysiwyg).

### State

| Name                        | Type      | Description                                                                                                                                   |
| --------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `savedLatestDataToFirebase` | `boolean` | If the user has modified their notebook or not, and if it has been saved. This should be used for some sort of “saved” indicator to the user. |
| `errorSaving`               | `string`  | If there is any error saving the data to firebase, this error message will be set.                                                            |

### Props

| Name                     | Type                                 | Description                                                                  |
| ------------------------ | ------------------------------------ | ---------------------------------------------------------------------------- |
| `user`                   | `Firebase.User`                      | Current logged in user                                                       |
| `userNotebookContent`    | `NotebookContent`                    | User’s notebook content to be rendered by React-Draft-WYSIWYG                |
| `setUserNotebookContent` | `(content: NotebookContent) => void` | Sets the user’s notebook content in the parent component (`WriteAndPreview`) |

### Functionality

| Name                                  | Parameters      | Return                   | Behavior                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------- | --------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sendUserNotebookContentToFirebase()` | `None`          | `None`                   | Takes the state of the user notebook content, converts it to HTML, and stores it in Firebase. It converts it to HTML so that the back end service can immediately send emails out using the rendered notebook. If successful, it sets the state `savedLatestDataToFirebase` to `true`, otherwise it sets the error of `errorSaving` to the error received from Firebase. |
| `setErrorSaving()`                    | `error: string` | `None`                   | Sets the `errorSaving` state to the provided string                                                                                                                                                                                                                                                                                                                      |
| `resetErrors()`                       | `None`          | `None`                   | Resets all the error states to empty strings                                                                                                                                                                                                                                                                                                                             |
| `uploadImageToFirebase()`             | `Event`         | `{data: {link: string}}` | The callback function that React-Draft-WYSIWYG takes for uploading images and putting in the image to the editor. It will upload an image to Firebase storage.                                                                                                                                                                                                           |
| `getLastEditedOverDayAgo()`           | `None`          | `boolean`                | In order to determine if a prompt should be shown, we should check if the last edited time was over a day ago. This is the easiest way to check for a minimum viable product. ASSUMPTION MADE: User only edits their notebook the day of.                                                                                                                                |
| `generatePrompt()`                    | `None`          | `String`                 | Generates a prompt based on the local time of day and month. Can be improved on in the future to support a larger range of prompts                                                                                                                                                                                                                                       |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id.

`setUserNotebookContent()` - Used as a callback function to lift up state when setting user notebook content.

`state.userNotebookContent` - Latest user notebook content

#### Outputs

`render`ed - React-Draft-WYSIWYG interface, submit button, error message block, prompt (possibly inside the React-Draft-WYSIWYG interface but if that becomes too difficult, maybe outside).

## PreviewComponent

PreviewComponent will show a preview of the user’s notebook content.

### State

None

### Props

| Name                  | Type              | Description                                                     |
| --------------------- | ----------------- | --------------------------------------------------------------- |
| `userNotebookContent` | `NotebookContent` | User’s notebook content to be rendered in the preview component |

### Functionality

None, it just displays the notebook content

### Connections

#### Inputs

`props.userNotebookContent` - The user’s notebook content from the WriteAndPreviewComponent

#### Outputs

`render`ed - The output HTML content of the notebook.

## RecipientList

Component responsible for rendering a user's recipient list. A recipient is someone who receives their email.

### State

| Name           | Type     | Description                                                                                   |
| -------------- | -------- | --------------------------------------------------------------------------------------------- |
| `recipients`   | `array`  | The user's list of recipients as an array of objects with firstName, lastName, and email keys |
| `errorLoading` | `string` | If there is an error loading the data from Firebase, this error message will be set           |

### Props

| Name   | Type            | Description            |
| ------ | --------------- | ---------------------- |
| `user` | `Firebase.User` | Current logged in user |

### Functionality

| Name                | Parameters      | Return | Behavior                                                                                                                                                                                                      |
| ------------------- | --------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fetchRecipients()` | `None`          | `None` | Queries Firebase for the user's list of recipients. If successful, it sets the state `recipients` to a list of recipients, otherwise it sets the error of `errorLoading` to the error received from Firebase. |  |
| `setErrorLoading()` | `error: string` | `None` | Sets the `errorLoading` state to the provided string                                                                                                                                                          |
| `resetErrors()`     | `None`          | `None` | Resets all the error states to empty strings                                                                                                                                                                  |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id and fetching their recipient list

#### Outputs

None, although our app wraps every list item (see RecipientDetail) in a Link tag that specifies that recipient's detail page. E.g. `<Link to="/users/42">...</Link>`. Our detail view will use the uid in the URL to render its information.

## RecipientDetail

Component that enables the user to view and edit the contact details of a single recipient.

### State

| Name            | Type      | Description                                                                                                                 |
| --------------- | --------- | --------------------------------------------------------------------------------------------------------------------------- |
| `isEditing`     | `boolean` | Indicates whether the user is viewing or editing the recipient                                                              |
| `firstName`     | `string`  | Recipient's first name. Value comes from the API but is also used to store a user's edits before we send them to our server |
| `lastName`      | `string`  | Recipient's last name. Value comes from the API but is also used to store a user's edits before we send them to our server  |
| `email`         | `string`  | Recipient's email. Value comes from the API but is also used to store a user's edits before we send them to our server      |  |
| `errorLoading`  | `string`  | If there is an error loading the data from Firebase, this error message will be set                                         |
| `errorSaving`   | `string`  | If there is an error saving edits to Firebase, this error message will be set                                               |
| `errorDeleting` | `string`  | If there is an error deleting the user, this error message will be set                                                      |

### Props

`props.user` - The authenticated user, for later grabbing the user’s user id and fetching the information of the recipient the user is viewing.

We get the recipient's ID from the URL (e.g. /users/42), which is why we do not have to pass it into any functions.

### Functionality

| Name                             | Parameters      | Return | Behavior                                                                                                                                                                                                                                             |
| -------------------------------- | --------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fetchRecipient()`               | `None`          | `None` | Queries Firebase for the details of the recipient. If successful, it sets the state `firstName`, `lastName`, and `email`, otherwise it sets the error of `errorLoading` to the error received from Firebase.                                         |  |
| `setErrorLoading()`              | `error: string` | `None` | Sets the `errorLoading` state to the provided string                                                                                                                                                                                                 |
| `sendRecipientEditsToFirebase()` | `None`          | `None` | Takes the user's edits to a recipient and sends them to Firebase. If successful, it programmatically redirects the user to the RecipientList component, otherwise it sets the error of `errorSaving` to the error received from Firebase.            |
| `setErrorSaving()`               | `error: string` | `None` | Sets the `errorSaving` state to the provided string                                                                                                                                                                                                  |
| `deleteRecipient()`              | `None`          | `None` | Delete's the recipient by modifying the user's recipient list in Firebase. If succesful, it programmatically redirects the user to the Recipient List component, otherwise it sets the error of `errorDeleting` to the error received from Firebase. |
| `resetErrors()`                  | `None`          | `None` | Resets all the error states to empty strings                                                                                                                                                                                                         |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id and fetching the information of the recipient in question

#### Outputs

None

## RecipientAdd

### State

| Name          | Type     | Description                                                                           |
| ------------- | -------- | ------------------------------------------------------------------------------------- |
| `firstName`   | `string` | Recipient's first name. We include this value in the API call that adds the recipient |
| `lastName`    | `string` | Recipient's last name. We include this value in the API call that adds the recipient  |
| `email`       | `string` | Recipient's email. We include this value in the API call that adds the recipient      |
| `errorSaving` | `string` | If there is an error saving the recipient to Firebase, this error message will be set |

### Props

`props.user` - The authenticated user, for later grabbing the user’s user id and adding the recipient to their recipient list.

### Functionality

| Name                        | Parameters      | Return | Behavior                                                                                                                                                                                                      |
| --------------------------- | --------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sendRecipientToFirebase()` | `None`          | `None` | Takes the new recipient and sends them to Firebase. If successful, it programmatically redirects the user to RecipientList, otherwise it sets the error of `errorSaving` to the error received from Firebase. |
| `setErrorSaving()`          | `error: string` | `None` | Sets the `errorSaving` state to the provided string                                                                                                                                                           |
| `resetErrors()`             | `None`          | `None` | Resets all the error states to empty strings                                                                                                                                                                  |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id and saving the new recipient

#### Outputs

None

## NotificationPermissions

### State

None

### Props

`props.user` - The authenticated user, for determining the user's notification token and saving this token to the user's Firebase profile

### Functionality

| Name                    | Parameters             | Return   | Behavior                                                                                                                                                                                                                                                                            |
| ----------------------- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requestPermissions()`  | `None`                 | `string` | Triggers the browser's notification request window. If successful, it returns the user's Firebase Cloud Messaging token and calls `sendTokenToFirebase` with the token. If unsucessful, it calls sendTokenToFirebase with `null`.                                                   |
| `sendTokenToFirebase()` | `token: string | null` | `None`   | Saves the user's Cloud Messaging token to Firebase. Saves `null` if the user did not enable notifications. We use this token to send the user push notifications. To not interrupt the core experience, this function fails silently and does not modify state to display an error. |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s recipient token and saving it to our server

#### Outputs

None

## SendComponent
Send is a component that allows the user to send their notebook content to recipients. 

### State

| Name | Type | Description | 
|---|---|---|
| `sentLastestNotebookToRecipients` | `boolean` | If the user has sent their notebook or not, and if it was successfully sent. This should be used for some sort of “sent” indicator to the user. | 
| `errorSending` | `string` | If there is any error sending the data to the backend, this error message will be set. |

### Props

| Name | Type | Description | 
|---|---|---|
| `user` | `Firebase.User` | Current logged in user |
| `recipients` | `Recipient` object | List of recipients to send email to |
### Functionality

| Name | Parameters | Return | Behavior |
|---|---|---|---|
| `sendEmail()` | `userID` | `None` | Calls the backend endpoint to send email of the current month of the current user given the userID. If successful, it sets the state `sentLastestNotebookToRecipients` to `true`, otherwise it sets the error of `errorSending` to the error received from the backend. |
| `setErrorSending()` | `error: string` | `None` | Sets the `errorSending` state to the provided string | 
| `resetErrors()` | `None` | `None` | Resets all the error states to empty strings |

### Connections

#### Inputs

`props.user` - The authenticated user, for later grabbing the user’s user id.
`props.recipients` - The list of recipients, for sending in request body to backend.

#### Outputs

`PreviewComponent` - Provides `PreviewComponent` a way to send the previewed notebook.


# Back end

Our Node.js (Express) server will interface with our client and Firebase database to handle email and push notifications.

## push-notifications.js

| Name                                                       | Parameters                                                    | Return  | Behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------- | ------------------------------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fetchAllUsers()`                                          | `nextPageToken?: string`                                      | `array` | Fetches all the users from our Firebase database, with a limit of 1000 users at a time. Requires access to the globally initialized firebase-admin SDK. Optionally takes in a Firebase nextPageToken to control which 1000 users to load. Per the Firebase docs, if no pageToken is provided, this function will return all users ordered by uid. If successful, returns the users as an array. Every user object has a Cloud Messaging token we will use for push notifications. If unsuccesful, throws an error that we handle using a try/catch block. |
| `sendPushNotification(message, link, tokens)`              | `message: string`, `link: string`, `tokens: array of strings` | `None`  | Sends a push notification with the provided message and onOpen link to a set of users specified by tokens. Tokens is an array with the Cloud Messaging tokens of the users who will receive the notification. If successful, sends the push notification to the users in question. If unsuccesful, throws an error that we handle using a try/catch block.                                                                                                                                                                                                |  |
| `schedulePushNotification(schedule, sendPushNotification)` | `schedule: string`, `sendPushNotification: function`          | `None`  | Uses `node-cron` to call the function sendPushNotification on a regular schedule. Cadence is specified in cron format (e.g. `* * * * *`) If succesful, console.logs a timestamp and the push notification it sent. If unsuccessful, console.logs a timestamp and an error string.                                                                                                                                                                                                                                                                         |  |

## POST /SendEmail 
/SendEmail will use from the request and hit the SendGrid API to send emails to specified recipients.

### Inputs
`req.body` - /SendEmail will take in a request body.
* `recipients`: list of recipients passed on from front end
* `userid`: userid to get notebook from Firebase
* `month`: month of notebook to get from Firebase

### Outputs
`res.json` - /SendEmail will return a result json
* `statusCode`: 200 when successful or 400 if failed
* `error`: returns error if failed

### SendGrid API
https://github.com/sendgrid/sendgrid-nodejs/blob/master/packages/mail/USE_CASES.md
We will be using the Mail Service for the Sendgrid v3 Web API.

