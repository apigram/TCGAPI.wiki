Installation of the Pokemon Trading Card Game Collection API is fairly simple if you are hosting a WAMP/LAMP or XAMPP server:
1. Extract the release into a web-accessible folder.
2. Modify database.php within the protected/config directory to point TCGAPI to the database you are using.
3. Create the tcgmanager schema/database in the DBMS of your choice.
4. Run all Yii migrations using the following console commands:
    - `cd /path/to/webroot/protected`
    - `yiic migrate up`

This will set up the database to accept API requests from external sources.

