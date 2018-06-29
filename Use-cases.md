## Guest
As a guest I want to..
 - ... I want to sign up to create a team
 - ... I want to sign into an existing team
 - ... I want to accept an invitation 

As a guest signing up to create a team I want to..
 - ... verify my email address
 - ... create a team

As a guest accepting an invitation I want to..
 - ... create an account
 - ... sign into an existing account
 - ... join the team

As a guest signing into an existing team I want to..
 - ... choose the team I'm signing into (/team/{teamname})

-------------

## Member
As a member of a team I want to..
 - ... have a free limited trial or a limited access team
 - ... use the contact features
 - ... connect to another account

## Team owner
As a team owner I want to..
 - ... invite new members
 - ... manage the team
 - ... edit permissions
 - ... edit members names
 - ... edit roles and role members
 - ... manage billing and plans

-------------

## Profiles

Every membership in a team is its own user. This allows you to join multiple teams with multiple email address and password combinations. This allows the team owner to change the members name without affecting other teams. 
A team owner can also deactivate and reactivate a member as needed. 

-------------

welcome->create a team->enter user info->accept email verification->get shown "team creation" page->enter team details->get shown "we'll let you know once you're ready" page->refresh or wait for success email


slack: create team->enter email->get sent email (going back to create workplace remembers that i was on step verification)-> you enter the code, ajax happens->you are asked for your full name and your optional display name
->enter why you are using slack->enter your team name->enter your url (prefilled)->create team (ajax), once done you are readirected to send invitations->and signed in


invite process: email is received->noch kein konto mit der mail gefunden, werde nach user infos gefragt->privacy accepten->invite step->done

