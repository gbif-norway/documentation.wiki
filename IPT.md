The Integrated Publishing Toolkit is an open source tool used to publish biodiversity datasets to the GBIF network.

We also host images for the https://www.gbif.org/dataset/88d6237c-fbce-4135-b509-0aeed1e4222e dataset at /gbif/www/static-images/klaus_hoiland

## IPT instances hosted by gbif.no

| IPT instance|Server|Data directory|
| ------------|------|--------------|
| [gbif.no](https://data.gbif.no/ipt/) | nhmbif | /gbif/ipt |
| [gbif.no sandbox](https://data.gbif.no/ipt-sandbox/) | nhmbif | /gbif/sandbox |

## Norwegian IPT instances not hosted by gbif.no (incomplete list)

|IPT instance|Managing node|
|------------|-------------|
|[NINA Data Registry](http://data.nina.no:8080/ipt/)|NINA|
|[ADB IPT](https://ipt.artsdatabanken.no/ipt/)|Artsdatabanken|

## IPT upgrades

* Make sure to back up the data directories – `/gbif/ipt` and `/gbif/sandbox`
* Download the [Latest version of the IPT](https://gbif.org/ipt/)
* Upload the latest version of the .war file (ipt-x-x-x.war) using the tomcat web interface
** Alternatively, stop tomcat (`service tomcat stop`, copy the latest version of the IPT (ipt-x.x.x.war) to `/var/lib/tomcat/webapps/ipt-sandbox.war` and `/var/lib/tomcat/webapps/ipt.war` and restart tomcat (`service tomcat start`)
* Follow the on-screen instructions [here](https://data.gbif.no/ipt) and [here](https://data.gbif.no/ipt-sandbox) to complete the upgrade

* If the IPT instance needs to grab data from SQLite or Oracle https://www.oracle.com/database/technologies/jdbc-ucp-122-downloads.html, add the JDBC driver as explained  [here](https://github.com/gbif/ipt/wiki/IPT2DatabaseConnection.wiki)

## Troubleshooting

### Help, the IPT is down!

* Is tomcat running? If not, do `service tomcat start`
* Is lighttpd running? If not, do `lighttpd -f /etc/lighttpd/lighttpd.conf`

### IPT/Tomcat is not allowed to write to the IPT data directory

Probably an SELinux thing - try the following:

* `grep tomcat /var/log/audit/audit.log | audit2allow -M ipt`
* `semodule -i ipt.pp`

To view audit log results in a human readable format with dates use ausearch: `grep -i tomcat /var/log/audit/audit.log | ausearch -i`

More information about [SELinux](https://www.uio.no/tjenester/it/maskin/linux/hjelp/drift/selinux.html) from the university IT department [USIT](https://www.uio.no/english/services/it/).

### IPT/Tomcat can no longer access MariaDB/MySQL (jdbc connection error)

Also probably SELinux

* `sealert -a /var/log/audit/audit.log` Will display a list of apps that selinux is blocking, and provide instructions on how to give the apps permissions/access

A good guide to troubleshooting is here: https://www.serverlab.ca/tutorials/linux/administration-linux/troubleshooting-selinux-centos-red-hat/

