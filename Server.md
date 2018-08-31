This is a list of the tools and environment used for the website

* ubuntu 	16.04
* apache 	2.4
* python 	2.7


File Structure of notable files


`/var/www/...
    … ptcFlaskApp/

	…	ptc/`

		`…	__init.py__`
		`…	static/`
		`…	templates/`
		`…	venv/`

	`…	ptc.wsgi`



/etc/apache2/sites-available/...

	… 	ptc.conf


NOTE: ptc.wsgi should be an executable


$ cd /var/www/ptc/ptc/
$ . venv/bin/activate

$ sudo a2ensite ptc


$ sudo service apache2 reload
		OR
$ sudo service apache2 restart





