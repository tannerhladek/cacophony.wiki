# Sign Up
### User Story
* As an unregistered user, I want to be able to create an account and access Cacophony via a sign-up form
### Acceptance Criteria
* On Splash Page there is a signup button
* After clicking signup you get redirected to a signup form/page
* After filling out signup form and clicking signup button you are redirected to your home page

# Log In
### User Story
* As a registered user, I want to be able to login and access Cacophony
### Acceptance Criteria
* On Splash Page there is a login button
* After clicking login you get redirected to a login form/page
* After entering credentials and submitting, you get redirected to your home page

# Demo User
### User Story
* As an unregistered user, I want to be able to demo Finstagram
### Acceptance Criteria
* On Splash Page there is a demo button
* After clicking demo button, you are logged in as a demo user and redirected to the demo user's home page

# Log Out
### User Story
* As a registered and logged in user, I want to be able to log out of Cacophony
### Acceptance Criteria
* A registered and logged in user has a profile button, clicking on the profile settings button will direct you to a profile modal
* Clicking the logout button will log out the user and redirect them to the splash page

***

# Servers
### User Story
* As a registered and logged in user, I want to be able to create a server, edit the server name, and delete the server
### Acceptance Criteria
* On the left-sidebar, there is a plus sign under the current servers a user is a member of.
* Clicking that button will display a modal/form to create a new server
* Entering the information (server name + image) and clicking submit will create a server and add it to a users list of servers (left-sidebar)
* Clicking the dropdown arrow next to a server's name will give the option to edit server info, delete the server, or invite to server (server owner)
* Clicking the delete button will display a modal to verify deletion and allow the server owner to confirm or cancel
* Clicking the edit button will display a modal to where the server information is editable
* Clicking the invite to server button generates an invite link that can be sent to other users

***

# Channels
### User Story
* As a logged user, I want to be able to create channels (threads) within servers, edit my channels, and delete my channels (server owner)
### Acceptance Criteria
* Within each server, there is a list of channels (this list appears next to the left-sidebar)
* If a user is the server owner, there is a '+' at the top of the channels list
* Clicking the '+' will display a modal/form to create a channel
* Entering a channel name and submitting will create the channel close the modal, and re-render the page with the new channel in the channel list
* Hovering over a channel name will display a settings icon next to that channel
* Clicking the setting icon will open a modal/form where editing the channel name or deleting the modal are possible

***

# Messaging
### User Story
* As a registered and logged in user, I want to be able to create, edit, and delete messages within server's I am a member of.
### Acceptance Criteria
* Within a a channel on a given server, there is a message input field / send button at the bottom of the page.
* Upon entering text in this field and clicking submit, the message populates the messages feed for the given channel.
* If a user is a message owner, when they hover over the message in the feed, an 'edit/delete' icon appears.
* Clicking this icon will open a modal where a user can edit the message content or delete the message.





