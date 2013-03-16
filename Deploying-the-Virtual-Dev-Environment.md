Install vagrant, virtualbox and pip. On Linux:
```
 sudo apt-get update
 sudo apt-get install vagrant python-pip 
 sudo pip install fabric
```

Get the land_owner_tools repo, and fire up the virtual dev environment
```
 git clone https://github.com/Ecotrust/land_owner_tools.git
 cd land_owner_tools/
 vagrant up
 fab dev init
 fab dev create_superuser
 fab dev restart_services
```