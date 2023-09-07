## 1. Install IRIS Web
Install IRIS on a server of your choice. I recommend using the docker-compose file provided in the IRIS repository. You can find it here, along with the installation instructions: https://github.com/dfir-iris/iris-web

## 2. Install IRIS-SOAR
Clone the IRIS-SOAR repository to your server. You can do this by running the following command:
```
git clone https://github.com/maof97/IRIS-SOAR.git
```
Then edit the config file 'config.py' to your needs. You can find the config file in the 'config' folder. The config file is well documented and should be self-explanatory.
In the config you can make use of environment variables. This is useful if you want to avoid storing sensitive information like passwords in the config file. To use environment variables in the config file use the following syntax: $YOUR_ENV_VAR. E.g. if you want to use the environment variable 'ELASTIC_PASSWORD' you would write $ELASTIC_PASSWORD in the config file.

 Then you can set the environment variable in your shell before starting the daemon script. E.g.:
```
export ELASTIC_PASSWORD=yourpassword
```

You can also edit the playbooks to your needs. You can find the playbooks in the 'alert_playbooks' and 'case_playbooks' folders. The playbooks are well documented and should be self-explanatory. For more information on how each playbook works please refer to the wiki page 'How it works' found here: https://github.com/maof97/IRIS-SOAR/wiki/How-it-works

# 3. Start IRIS-SOAR
Starting and managing IRIS-SOAR exclusivly happens through the 'iris-soar.py' script file. DO NOT USE the 'isoar_daemon.py' script directly. The 'iris-soar.py' script will start the daemon script in the background and also provide a CLI to manage the daemon script. To start IRIS-SOAR run the following command:
```
python3 iris-soar.py --start
```

Other available commands are:
```
python3 iris-soar.py --stop
python3 iris-soar.py --restart
python3 iris-soar.py --status
```

