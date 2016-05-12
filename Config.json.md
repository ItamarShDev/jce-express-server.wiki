This is the main configuration files.

It is in [JSON](http://www.w3schools.com/json/) format.

This files usually holds basic app configuration such as users, db login, and default values for system configs.

To use any value from this file in the code, just use:
```javascript
var config = require('config.json')('config/config.json'); //get config json
```
then you can use is like an object like ```var db = config.db; ```