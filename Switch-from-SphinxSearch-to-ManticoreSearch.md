**Installing and running**

Packages of latest GA release can be downloaded from http://www.manticoresearch.com/downloads

`$ wget https://github.com/manticoresoftware/manticore/releases/download/x.y.z/manticore_z.y.z.deb`

`$ sudo dpkg -i manticore_x.y.z.deb`

**Start the service:**

`$ systemctl start manticore`

or

`$ service manticore start`

depending on the distribution used.

At this point you can start using Manticore Search. The configuration file is located at /etc/sphinxsearch/sphinx.conf.
The default configuration comes with an empty RT index ready to be used and a sample plain index and interfaces SphinxQL on port 9036 and native API on port 9312.

## Migrating from Sphinx

Manticore packages uses the same location for the configuration file : `/etc/sphinxsearch/sphinx.conf` or `/etc/sphinx/sphinx.conf`, depending on distribution.

What changed is the user under which searchd runs and the folders used. Sphinx ran under a `sphinx/sphinxsearch` user and use `/var/lib/sphinxsearch`, `/var/log/sphinxsearch` and `/var/run/sphinx` folder.

Manticore run under a `manticore` user and default folders are `/var/lib/manticore`, `/var/log/manticore` and `/var/run/manticore`.

First stop the Sphinx service, with service sphinxsearch stop or systemctl stop sphinx, depending on the distribution used.

You can upgrade directly using dpkg -i package or rpm -Uvh package and choose to keep the existing sphinx.conf.

As the Manticore service uses `/var/run/manticore` to check the existence of the pid file, the only change needed in sphinx.conf is to change the location of pid_file to `/var/run/manticore/searchd.pid`. We recommend changing the location of the pid file in sphinx.conf rather then editing the manticore.service file as future upgrades can overwrite changes made in the service file and re-patching will be required.

Next is to set permission on existing Sphinx folders to manticore user.

At this point you can start the Manticore service with service manticore start or systemctl start manticore.

References:

[Installing and running](https://docs.manticoresearch.com/latest/html/getting-started/official-packages.html#installing-and-running)

[https://manticoresearch.com/2018/08/13/migrating-from-sphinx/](https://manticoresearch.com/2018/08/13/migrating-from-sphinx/ )