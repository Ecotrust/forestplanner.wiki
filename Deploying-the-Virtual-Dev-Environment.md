Install vagrant, virtualbox and pip. On Linux:
```
 sudo apt-get update
 sudo apt-get install vagrant python-pip 
 sudo pip install fabric
```

Get the land_owner_tools repo, and fire up the virtual dev environment
```
 git clone https://github.com/Ecotrust/madrona.git
 git clone https://github.com/Ecotrust/cost_model.git
 git clone https://github.com/Ecotrust/harvest-scheduler.git
 git clone https://github.com/Ecotrust/land_owner_tools.git
 cd land_owner_tools/
 vagrant up
```

Then shell into the virtual machine for some quick fixes

```
 vagrant ssh

 # wierd bug no. 1
 # comment out the `from __future__ import unicode_literals` line in 
 vi /usr/local/venv/lot/lib/python2.7/site-packages/allauth/socialaccount/south_migrations/0012_auto__chg_field_socialtoken_token_secret.py

 # Wierd bug no. 2
 # an ubuntu error that redirects /usr/local/venv to /usr/venv. Try this:
 sudo ln -s /usr/local/venv /usr/venv
 
 exit
```

Back in the local project shell
```
 fab dev init
 fab dev create_superuser
 fab dev restart_services
```

Only two things are missing now:

* the raster data (2+GB). Though the app might function marginally without it, it is basically required for any real testing or use; install with `fab dev import_data` and wait...
* the social auth keys. Not really required for local dev unless you want to test facebook/google logins; Get the fixture at `gis/projects/projects2011/LandOwnerTools/data/Fixtures` and `python manage.py loaddata secret_socialapps.json`


If you're having problems with supervisord:
```
vagrant ssh
sudo rm /var/run/supervisor.sock 
sudo service supervisor start
```

Finally, you must modify `server_name` to `localhost` in `/etc/nginx/sites-enabled/forestplanner` and comment out the section creating a permanent rewrite to 'forestplanner.ecotrust.org'. After that `fab dev restart services`.

Install cost model (note: same process for harvest scheduler but that is not currently used)
```
cd /usr/local/apps/cost_model
sudo python setup.py develop 
```

You should be able to access the following urls:

* http://localhost:8080 (app served by uwsgi/nginx)
* http://localhost:5555 (celery task monitoring)
* http://localhost:8000 (nothing... but it's recommended to use this for django's runserver while developing)

You can get by with editing your local checkout of the code, running `fab dev runserver` and other fabric commands. But sometimes it's necessary to get to the guest box's shell. Use `vagrant ssh` or `ssh -P 2222 vagrant@localhost` 