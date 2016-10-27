# Setup

### Server Setup
1. Clone this repository to a server
2. Ensure that you have your web-root of Apache/Nginx pointing towards the public directory
 * For those using Nginx/Lighttpd, you'll need to configure your own rewrite rules based on the public/.htaccess file.
3. Follow all instructions in the README file.
4. All done!

### Creating an admin account
In order you setup the website for use, you'll need to ensure that a single user is entered into the system.  There are three ways you can do this.

#### Method 1
* Visit `http://www.yourwebsite.com/admin`
* Complete the VATSIM login process
* Change the `admin` field in the `users` table, for your user, to `1`
* Visit `http://www.yourwebsite.com/admin`
* You will be taken to the setup page

#### Method 2
* Create a new entry in the `users` table of the database
* Complete all fields, ensuring `admin` is set to `1`

#### Method 3
* Run `php artisan tinker` from the command line on your server.
* Enter
```php
$account = new \CTP\Model\User;
$account->id = 980234;
$account->name_first = "Anthony";
$account->name_last = "Lawrence";
$account->email = "artisan@anthonylawrence.me.uk"
$account->admin = 1;
$account->save()
```
* Visit `http://www.yourwebsite.com/admin` to complete the setup.

### Website setup

Once you visit `http://www.yourwebsite.com/admin` you will be forced to complete the settings for the website.  There are very few that are mandatory, but they are clearly marked:
* Code (i.e. WB17)
* Name (i.e. Cross The Pond Westbound 2017)
* Direction (i.e. westbound)
* Date (i.e. 2017-04-10)
* Start (i.e. 10:00:00)
* Finish (i.e. 18:00:00
* Authorisation Code
 * This will be required whenever destructive actions are performed.  Do not lose, or forget it, as you will not be able to run important flight management scripts without it!
All settings can be edited at a future point.
