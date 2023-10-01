<a id="#"> </a>

### Workflows and how to use the software

replace me: how a user would go about performing anything PASS is capable off. This will include screenshots but does not need to be completed until the UI is more refined to reduce duplication of this documentation.

Instructions as of April 10, 2023

- A. With pass running: INSTRUCTIONS TO BE WRITTEN.
___
- B. To login:
 1. Find the “Login” button below “Getting Started with PASS” *
 2. Login to Solid Pod by typing the user’s Username and Password on Solid’s Login form
If user does not have a Solid account, create an account by clicking on the “Create an account” link below the login form
 1. Click “Log In” on the login form
* If a user had logged in previously on the same browser in an existing session, Solid will remember if you’ve previously logged in, so logging in from the same browser after logging out will immediately send user to PASS instead of Solid’s Login form
___
- C. To logout (of PASS):
 1. See Important notice first***
 2. Find the “Logout” button below “Getting Started with PASS”
 3. Logout of PASS by clicking on the “Logout” button
* Important notice: Steps 2 and 3 only logs users out of PASS. However, this does NOT log out of the user’s Pod from Solid apparently. To fully log out from PASS, users must also log out from their Solid Identify Provider (or IDP).
** For developers, the IDP is opencommons.net. Logging out from the IDP can be achieved by using the link next to “WebID” (additional details will be provided in the next section, but ideally, you log out of the IDP first before logging out from the App). This seems to be a major UX issue for Inrupt, an issue that doesn’t seem to be resolved yet from Inrupt’s client libraries, see the following links for more details: Log out from IDP when logging out of App, If app is offline, shouldn't user be logged out of Pod?

However, it might be due to the fact that it is a server side issue since it’s opencommons.net (the IDP) that’s providing PASS with its JWT tokens and authenticating them and can only be resolved there
___
- D. To logout (of Solid IDP, i.e. opencommons.net):
 1. Click on the link next to “WebID” in the Login/Logout Section
 2. Enter the new window or tab provided by the link
 3. Click on the Login button location on the top right of the Solid Application
 4. Click on the button that shows your Pod URL now located in the middle of the screen
 5. Around the area where the Login button used to exist, hover over the icon next to the ? to display a drop down menu
 6. From there, select “Log out”, this should log you out from the IDP, however, you could still access some features in PASS since it retains token information from IDP until the user logs out from there
___
- E. To check on your pod:
 1. Click on the blue link next to “WebID” under the “Logout” button
 2. Click on the “S” (Solid’s Logo)
 3. Click on the “Folder” icon below the “S”
___
- F. To add users to a users list:
 1. (Optional) Navigate to “Home” if you’re in “Forms” by clicking on “Home” link above “Log Out”
 2. Search for the “Manage Users” section
 3. Fill out the Pod URL of the user you wish to add in the form of <username>.opencommons.net (where <username> can be replaced with the other user’s Pod username, for example user123.opencommons.net)
 4. Click on “Add User”
___
- G. To select a user for cross pod interactions:
 1. (Optional) Navigate to “Home” if you’re in “Forms” by clicking on “Home” link above “Log Out”
 2. Navigate to “Forms” by clicking on the link next to “Home”
 3. Perform cross pod interactions (See instructions K or L)
___
- H. To upload a document onto your pod:
 1. (optional) Navigate to “Forms” by clicking on “Forms” link above “Log Out” if you’re in “Home”
 2. Search for the “Upload Document” section
 3. Select the document type you wish to upload onto your pod by clicking on the dropdown menu next to “Select document type to upload:”, and clicking on the document you wish to upload *
 4. (If applicable) Select an expiration date by clicking the “calendar” icon below the dropdown menu or type in the date by keyboard **
 5. Type in a description for the document you wish to upload onto your pod
 6. Select a file you wish to upload by clicking on the “Choose File” button (on Chrome or Safari) or “Browse…” button (on Firefox), this will prompt your browser’s default file browser
 7. Select on the file you wish to upload from your browser
 8. Finish the selection by clicking the Open button from the file browser (or hit the “Enter” key)
 9. Click on “Upload file”

*  For now, there are only three options: Bank Statement, Passport, and Driver’s License. These may change in the future.
** If not date is set, the date by default will be set to “Not available” to indicate no date has been set
___
- I. To search for a document in your pod:
 1. (optional) Navigate to “Forms” by clicking on “Forms” link above “Log Out” if you’re in “Home”
 2. Search for the “Search Document” section
 3. Select the document type you wish to search for in your pod by clicking on the dropdown menu next to “Select document type to search:”, and clicking on the document you wish to search for
 4. Click on “Get Document” (link to document container url will appear below “Get Document” button)
___
- J. To delete a document from your pod:
 1. (optional) Navigate to “Forms” by clicking on “Forms” link above “Log Out” if you’re in “Home”
 2. Search for the “Delete Document” section
 3. Select the document type you wish to delete from your pod by clicking on the dropdown menu next to “Select document type to delete:”, and clicking on the document you wish to delete from your pod
 4. Click on “Delete Document”
___
- K. To set another user’s permission to a specific document in your Pod:
 1. (optional) Navigate to “Forms” by clicking on “Forms” link above “Log Out” if you’re in “Home”
 2. Search for the “Permission to Files” section
 3. (optional) If user was not selected from “Users List”, type the other user’s Pod url you wish to give/revoke permission to in the form of: <username>.opencommons.net inside the input box (where <username> can be replaced with the other user’s Pod username, for example user123.opencommons.net)
 4. Select the document type you wish give/revoke permissions to by clicking on the dropdown menu next to “Select document type:”, and clicking on the document you wish to set permissions for
 5. To “Give” permission to other user, click on the circle to the left of “Give”, otherwise, to “revoke” permission, click on the circle to the left of “Revoke” and right of “Give”
 6. Click on “Set Permission” button
___
- L. To search for another user’s document in their pod:
 1. (optional) Navigate to “Forms” by clicking on “Forms” link above “Log Out” if you’re in “Home”
 2. Search for the “Cross Pod Search” section
 3. (optional) If user was not selected from “Users List”, type the other user’s Pod url you wish to search from in the form of: <username>.opencommons.net inside the input box (where <username> can be replaced with the other user’s Pod username, for example user123.opencommons.net)
 4. Select the document type you wish to search in the other user’s Pod by clicking on the dropdown menu next to “Select document type to search:”, and clicking on the document you wish to search for
 5. Click on “Search Pod” (link to document container url will appear below “Get Document” button)
___

### User guides and manuals

replace me: any additional info a user will need to successfully use PASS/this section to possibly be removed. 

[Top of page ⬆️](#)