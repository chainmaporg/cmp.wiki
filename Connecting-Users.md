### User Privacy change: 
* Allow users to choose between "Display my profile" and "Hide my profile" in the same popup as user interests.
* Private user profile will be the original profile, now accessible only through logging in.
* Displayed profiles look like the original user profile except information such as the wallet, the email will be hidden. The displayed profile will allow other users to message the owner of the profile.

### New pages:
* Display all "display my profile" users on a "Users" page, sorted by token ranking.
* Users which select display my profile will have a public profile page.
* User message page.

### Backend changes:
* DB for storing messages, with future plans for encrypting messages with a key for user privacy.
* News routes for retrieving all displayed users, and retrieving/sending messages.
* Change users table to also stored display my profile information as a Boolean.
