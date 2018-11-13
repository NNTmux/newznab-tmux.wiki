## Email queue

NNTmux uses laravel queue to send various emails. 
These can be triggered manualy by running `php artisan queue:work` command, but that requires manual check and is not recommended way.

What we suggest is to use **supervisor**.

## Installing and configuring supervisor 

This is taken from laravel docs, https://laravel.com/docs/5.7/queues#supervisor-configuration and addapted for our use case.

### Installing Supervisor
Supervisor is a process monitor for the Linux operating system, and will automatically restart your queue:work process if it fails. To install Supervisor on Ubuntu, you may use the following command:

`sudo apt-get install supervisor`

### Configuring Supervisor
Supervisor configuration files are typically stored in the /etc/supervisor/conf.d directory. Within this directory, you may create any number of configuration files that instruct supervisor how your processes should be monitored. For example, let's create a laravel-worker.conf file that starts and monitors a queue:work process:

`[program:laravel-worker]`

`process_name=%(program_name)s_%(process_num)02d`

`command=php /var/www/NNTmux/artisan queue:work --sleep=3 --tries=3`

`autostart=true`

`autorestart=true`

`user=your user here`

`numprocs=8`

`redirect_stderr=true`

`stdout_logfile=/var/www/NNTmux/storage/logs/worker.log`


In this example, the numprocs directive will instruct Supervisor to run 8 queue:work processes and monitor all of them, automatically restarting them if they fail. Of course, you should change the queue:work sqs portion of the command directive to reflect your desired queue connection.

Starting Supervisor
Once the configuration file has been created, you may update the Supervisor configuration and start the processes using the following commands:

`sudo supervisorctl reread`

`sudo supervisorctl update`

`sudo supervisorctl start laravel-worker:*`

For more information on Supervisor, consult the [Supervisor Documentation](http://supervisord.org/index.html).
