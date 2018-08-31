(note that any instance of FlaskApp should be replaced with yout app name)


ubuntu 	16.04
apache 	2.4
python 	2.7


File Structure 


/var/www/...


… FlaskApp/

	…	FlaskApp/
		…	__init.py__
		…	static/
		…	templates/
		…	venv/

	…	FlaskApp.wsgi



/etc/apache2/sites-available/...

	… 	FlaskApp.conf


NOTE: FlaskApp.wsgi should be an executable


$ cd /var/www/FlaskApp/FlaskApp/
$ . venv/bin/activate

$ sudo a2ensite appname


$ sudo service apache2 reload
		OR
$ sudo service apache2 restart

If you're looking here for help, you have my condolences. Our advice is to work through the pain, and know that you'll be a better, stronger person once you break through to the other side.



