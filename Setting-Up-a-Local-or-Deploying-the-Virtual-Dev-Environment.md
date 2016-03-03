Install vagrant, virtualbox and pip. On Linux:
```
 sudo apt-get update
 sudo apt-get install vagrant python-pip 
 sudo pip install fabric
```

Get the land_owner_tools repo, and fire up the virtual dev environment. All of the following repos should be added under a parent directory (ie. forestplanner). A sample directory structure can be seen below.
```
-- forestplanner
  -- madrona
  -- cost_model
  -- harvest-scheduler
  -- land_owner_tools
```
Clone the following repos using the commands below and run vagrant up within your land_owner_tools directory:
```
 git clone https://github.com/Ecotrust/madrona.git
 git clone https://github.com/Ecotrust/cost_model.git
 git clone https://github.com/Ecotrust/harvest-scheduler.git
 git clone https://github.com/Ecotrust/land_owner_tools.git
 cd land_owner_tools/
 vagrant up
```

Make sure you have the correct dependencies for the project. Of note, some of the python modules that are used for Forest Planner require older versions (potentially due to incompatibilities in recent upgrades). You can view the _requirements_frozen.txt_ file to see what one user has used as his/her own sytem. Make the necessary changes to versioning within your local requirements.txt. It is not necessary to add all that is listed in _requirements_frozen.txt_ - as they will be added as dependencies of other modules.  

One module that you may need that is missing from both _requirements.txt_ and _requirements_frozen.txt_ is _django-redis-cache_. If so, you'll need to modify your _settings.py_ and your _requirements.txt_ file.
```
"BACKEND": "redis_cache.RedisCache",
"LOCATION": "127.0.0.1:6379",
```

When running Forest Planner locally, comment out madrona in _requirements.txt_. Furthermore, add _Django==1.4.5_ to madrona's _requirements.txt_. It currently will install the latest version of Django, which won't work. You'll then need to run _setup.py_ within your VM.

```
vagrant ssh
source /usr/local/venv/lot/bin/activate
cd /usr/local/src/madrona
sudo python setup.py develop
```

While still in your VM, you'll need to run your _requirements.txt_ file using pip prior to addressing the first bug below.

```
cd /usr/local/apps/land_owner_tools
pip install -r requirements.txt
```

Then address these quick fixes:

```
 # weird bug no. 1
 # comment out the `from __future__ import unicode_literals` line in 
 vi /usr/local/venv/lot/lib/python2.7/site-packages/allauth/socialaccount/south_migrations/0012_auto__chg_field_socialtoken_token_secret.py

 # weird bug no. 2
 # an ubuntu error that redirects /usr/local/venv to /usr/venv. Try this:
 sudo ln -s /usr/local/venv /usr/venv
 
 exit
```

Back in the local project shell. If you receive an ssh authentication error - see the step below this one.
```
 fab dev init
 fab dev create_superuser
 fab dev restart_services
```

For an ssh authentication error, add the following to your _fabfile.py_ on line 10 and rerun the commands above. Your password will be `vagrant`

```
env.disable_known_hosts = True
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

You then must modify `server_name` to `localhost` and comment out the section creating a permanent rewrite to 'forestplanner.ecotrust.org'. 
```
sudo vi /etc/nginx/sites-enabled/forestplanner
```

After that `fab dev restart_services`.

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