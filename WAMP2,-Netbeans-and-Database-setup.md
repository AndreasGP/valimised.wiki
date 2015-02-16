Step 1: Download netbeans
Step 2: Downlaod WAMPserver http://www.wampserver.com/en/

Install both. 
Setting up netbeans:
File - New Project - PHP - PHP Application from existing sources
Sources folder - browse and find the folder where the project is in.
Next 
RUnconfigurations:
Run as Local website
Index file -  find the index.php from inside the project catalogue

Since we are importin esisting project we need to tick the Copy sources folder to another location.
under copy to folder, default is C/wamp/www/htdocs folder it might be bit different on your computer.
Finish

next Tools - options - PHP
debugging tab 
change debugger port to 9010

WAMP settings.
Run wampserver
on taskbar near clock you should now have a wamp icon, left click on it.
PHP - php.ini
scroll to the end of file
ix xdebug is commented out, remove the comments
add these lines to the end
xdebug.remote_handler=dbgp
xdebug.remote_host=localhost
xdebug.remote_port=9010
xdebug.remote_autostart=0
xdebug.remote_connect_back=0
set this on
xdebug.remote_enable = on

Now WAMP and netbeans are setup and everything should work. start wamp by run all services and then put online. Run project on netbeans.

If everything is setup it should open up WAMP index page, just change the adress to http://localhost/htdocs/valimised/index.php and you should get the right page.

If you get some weird error, then it might be skype. 
in that case in skype go tools - options - advanced - connections and untick use port 80 and 443....
now error should be gone
restart skype.

NExt problem you will meet is database. 
download the database sql file
in WAMP indexpage (the one with all the links and stuff) open phpmyadmin, create a new database and then import the sql file into it.
restart all services.

Try getting on your webpage. 
IF you get DB_driver problem, thatm eans in www folder in codeigniter config the database.php has wrong settings. hostname is localhost, database is whatever name you gave it in phpmyadmin, username root, password is irrelevant.

now restart all services. Now everything should be up and running.
If problems persist google.
