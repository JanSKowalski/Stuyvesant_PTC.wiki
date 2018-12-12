# Stuyvesant PTC Site Wiki

## Hello there! 

Welcome to the wiki. We're kind of bare at the moment, but please help yourself to any knowledge we can offer you.

If you're the sysadmin for the PTC site, there might be a check-list for you on a separate page, depending on if I get to it. If you're interested in reviving this project, feel free to contact me. I'll saturate the wiki when a demand for it becomes apparent.

Twice a year, ~3,500 parents, ~280 student volunteers and one school administration will rely on you to run the site correctly. Other than maintaining a bug-free environment, your only other responsibility is to train the next sysadmin. Maintaining is boring though. You should be above your peers in web development ability by now, courtesy of the previous PTC sysadmin's training. Feel free to use the site as a testing grounds, and maybe even improve the site while you're at it.

Also something of relative importance, this site was built in a python 2.7 environment. I don't know how backwards compatible the python folks made 3.6, but this is something to keep in mind.

## Getting started

First off, we're going to assume you're working in a Linux-type environment. I have personally never used a mac or windows machine for coding, but google might be able to help if you have trouble.

Open up a terminal, and type the following:
`git clone git@github.com:Gingernetics/Stuyvesant_PTC.git`

Cd into the correct directory and run
`. ptc/venv/bin/activate`
This creates a [virtual environment](https://stackoverflow.com/questions/32756711/is-it-necessary-to-use-virtualenv-to-use-flask-framework)

To run the website,
`python run.py`

If you are missing python libraries (many are stored in the virtual environment under ptc/venv/, but I might have missed some), then install them and try again.

You should then get a lot of depreciation warnings and the general output
`  from flask.ext.login import UserMixin
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
 * Restarting with stat
  from flask.ext.login import UserMixin
 * Debugger is active!
 * Debugger PIN: 179-161-377
`

Open up [local host](http://127.0.0.1:5000/) in your favorite browser and you're good to go!




## How this wiki is organized

As you might have seen from the pages list, the information has been roughly split into three pages denoting their respective foci. They will often cross-reference each other, but if you can narrow down your error to a particular section of the site, that's as good a place to start as any.



