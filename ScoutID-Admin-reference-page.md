## Audience
This page is intended for ScoutID administrators to document the workflows in general, and specific clients in particular. It can be useful for developers to suggest integration paths when connecting your application.

## Google Workspace
* Create new client with protocol openid-connect in the scoutid realm.
* Client ID: [scoutkarens id]-google, for example 766-google
* Name: [id] [name] Google Workspace, for example "766 MS Google Workspace". 
* Description: Contact information to responsible for the scout group.
* Press Next.
* Client authentication: On
* Authorization: Off. Leave remaing off. Press Next.
* Root URL: https://accounts.google.com.
* Leave the others empty for now. Press Next. Open up the settings for the new client. Go to Credentials and copy Client secret. Send it to the contact person through an encrypted channel.
* Get back the callback url from the contact. Set it as the callback url. 