You can use the --local-monitoring argument to enable simple monitoring of the battery level. The application will shutdown the local machine if the level is below the predefined threshold. 

The default threshold is 50% which is the minimum safe level for Lead Acid batteries. If you want to define your own, you can use the argument --threshold and pass it the new percentage

Note that sudo is required so that the app has the permissions required to shutdown the machine.

``` bash
sudo sups --local-monitoring --threshold 30
```

The application cannot run as a service, so if you want to automatically shut the machine down in case of a power outage, you will have to run the app through cron.

To run the app every minute, you should edit root's cron file with

``` bash
sudo crontab -e
```
And add something like the following at the end of the file

``` bash
* * * * * sups --local-monitoring --threshold 45
```

The app shuts the machine immediately sending the command below to the system

``` bash
shutdown -P now
```

No delay is defined, since the minimum is 1 minute and this might create race conditions with cron running the 
command again, resetting the shutdown timer.