# Access 
1. ssh into admin 
2. ssh into realtimeffeed
3. cd DSMemberCounter

# Maintenance 
Assuming the app isn't crashing because of an error, it should automatically restart itself using forever and go back to normal. Regardless, 

`forever start|stop|restart app.js`

Logs can be found with `forever logs app.js`

For manually editing the count, edit the `count.json` file. 

Finally, in order to update the app just run `git pull` from its folder and `forever restart app.js`. 

# Contributing
1. `git clone` 
2. `npm install`
3. Create a /config folder and add app_config.json (For now contact Joe, it'll be on the tech wiki in a little bit)
4. `node app.js`

As for the Git flow, I'm not picky, a simple PR will do!