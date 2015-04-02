DSMemberCounter is in charge of updating the Drupal site and Lobby Dash with the total member count. It lives within the DS Network on BlackAngus in /var/www/DSMemberCounter -- It must run within the DS Network in order to open a connection with the Data teams MySQL server. 

For stopping / starting the app, please use the following,

`forever stop app.js`
`forever start app.js`

The app currently has multiple failsafes in place to prevent invalid or bad data from reaching external services. However, in the event these fail you can use the stop command above & manually change the member count in the Drupal Admin form at the following URL: https://www.dosomething.org/admin/config/dosomething/dosomething_user

For contributing, simply git clone, npm install & grab a copy of the config from Joe Kent (@deadlybutter). (Temporary solution)  