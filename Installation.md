To install SAMADhi, do the following:

* checkout or untar the archive 
* (only if you want to initialize the database), run mysql -u [user] -p < SAMADhi.sql
* edit SAMADhi.py and set login, password and database on line 5

To install the web interface,

* Download and install the last version of Xataface at http://xataface.com/
* copy the content of html/ in a place accessible by the webserver
* make sure that the webserver has write access to templates_c 
* set the database access credentials in conf.ini
* edit index.php to point to the Xataface installation

Once installed, you should connect to the web interface with the adminUser account (default password: ihDAMAS) and change the password. More users can be added via the interface in the users administration tab.