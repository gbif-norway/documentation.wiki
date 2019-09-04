| Name                   | Description                                                                                                                                                                                            | URL                                        | Location on server                                | Git repo                                                                                               |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| OLD Dugnadsportal      | Crowdsourcing annotations & transcriptions for citizen science                                                                                                                                         | data.gbif.no/dugnad                        | /gbif/dugnad? /gbif/www/dugnad? /gbif/neodugnad?  | bie@svindseth.jp:git/dugnad ? https://github.com/umeldt/dugnad ? https://github.com/gbif-norway/dugnad |
| NEW Dugnadsportalen    | Updated version of the old one                                                                                                                                                                         | dugnad.gbif.no                             | ?                                                 | ?                                                                                                      |
| Kart                   | A simple geolocation service                                                                                                                                                                           | data.gbif.no/kart                          | /gbif/www/kart                                    | https://github.com/gbif-norway/kart                                                                    |
| DwC Excel              | Darwin Core Excel template generator                                                                                                                                                                   | data.gbif.no/dwcexcel/                     | /gbif/www/dwcexcel                                | https://github.com/gbif-norway/dwcexcel                                                                |
| Repatriated            | ? (Appears to be data from other GBIF Norway IPTs, but what is the point of this?)                                                                                                                     | data.gbif.no/repatriated                   | /gbif/www/repatriated and /gbif/repatriated       | ?                                                                                                      |
| OLD resolver           | Mainly created to allow links to distinct individual records                                                                                                                                           | data.gbif.no/resolver                      | /gbif/resolver-n or /gbif/resolver                | https://github.com/gbif-norway/resolver                                                                |
| NEW resolver           | Dockerised version of the old one, with tests and all in python, with django and DRF                                                                                                                   | resolver.gbif.no                           | /nhm-ala/docker-www/resolver-docker               | https://github.com/gbif-norway/resolver-docker                                                         |
| NEW resolver populator | Dockerised python app which populates the resolver. Should be scheduled to run weekly                                                                                                                  | [none]                                     | /nhm-ala/docker-www/resolver-docker-populator     | https://github.com/gbif-norway/resolver-docker-populator                                               |
| NOT-ACTIVE DWClean     | Grabs data from MUSIT, cleans it and delivers it to our IPT.  Has been decommissioned as it would sometimes drop rows or fields.  Currently IPT datasets are connected directly to the MUSIT database. | [none]                                     | /gbif/dwc/                                        | https://github.com/gbif-norway/dwc-server                                                              |
| Dataset overview       | Generated static HTML page which is served via vortex                                                                                                                                                  | data.gbif.no/overview and gbif.no/datasets | /gbif/www/overview                                | https://github.com/gbif-norway/dataset-overview-table                                                  |


# data.gbif.no

Virtual machine running RHEL 7.3. Tomcat runs the IPT, the IPT sandbox and the IPT test are in /var/lib/tomcat/webapps. LightHTTPD runs /gbif/dugnad and /gbif/resolver-n/ (both the resolver and the resolver search). 

## Services

The following services are provided on data.gbif.no:

* [Annotation & transcriptions (dugnad)](https://data.gbif.no/dugnad/)
* [A simple geolocation service](https://data.gbif.no/kart/)
* [DwCexcel](https://data.gbif.no/dwcexcel/)
* [Norwegian GBIF data from nodes outside Norway](https://data.gbif.no/repatriated/)
* [GBIF.no's IPT instance](https://data.gbif.no/ipt/)
* [GBIF.no's sandbox IPT](https://data.gbif.no/ipt-sandbox/)
* [GBIF.no's test IPT](https://data.gbif.no/ipt-test/) Data dir /srv/datadir
* [The GBIF.no resolver](https://data.gbif.no/resolver/)
* MySQL (for specify databases and some IPT datasets
* Postgres server for our postgres databases, location is /gbif/pgdata/11/data/, not /var/lib/pgsql/11
* dwclean. Grabs data from MUSIT, cleans it and delivers it to our IPT.
    * This occurs nightly with a cronjob. `sudo crontab -ls` shows /gbif/dwc/hax/musit-alt triggers it by calling /gbif/dwc/hax/musit and then /gbif/dwc/hax/musitsql. 
    * /gbif/dwc/hax/musit does the following: for every dataset that should get imported from MUSIT, curl + unzip the file, and then run /gbif/dwc/hax/kvern on each one. Added Apr 2019 - Also copies unzipped multimedia files to new folders
        * /gbif/dwc/hax/kvern runs /gbif/dwc/bin/dwclean (a cleaning script) and then copies the text file results of the cleaning script into new folders
    * /gbif/dwc/hax/musitsql runs /opt/bin/csvimport on each of the cleaned text files. Added Apr 2019 - Also runs /opt/bin/csvimport-multimedia which makes a multimedia database table
    * /opt/bin/csvimport adds the cleaned text file result into a database table
    * Now decommissioned as it kept excluding data it shouldn't. Instead IPT connects directly to the MUSIT database.
* [Dataset overview page](https://data.gbif.no/overview/index.html)
    * /gbif/www/overview uses https://github.com/gbif-norway/dataset-overview-table to generate an overview table of datasets of Norway, similar to https://www.gbif.org/dataset/search?publishing_country=NO only showing more information and in tabular form. 
    * It refreshes each day at 1AM (0 1 * * * /gbif/www/overview/overview.py >> /gbif/www/overview/index.html)

# archive.gbif.no

Virtual machine running RHEL 7.3, provided by USIT. 

* Automatic data archiving archive.gbif.no. This is hosted on lighttpd (and something else?). Lighttpd is turned off at the moment, to turn it back on turn off the nginx reverse proxy (see below), and run `sudo systemctl start lighttpd`. 
* nginx-proxy, which acts as a reverse proxy for all our docker containers. It is itself a docker container. 

### About the nginx-proxy and the docker containers

There is a docker network (created by `sudo docker network create nginx-proxy`) which needs to be in every docker-compose.yml file. Every time a new Docker container is added to this network, nginx-proxy sees the event through the socket, automatically creates the configuration file needed to route traffic, and restarts nginx to make the changes available immediately. The nginx-proxy looks for docker containers with the VIRTUAL_HOST variable enabled. In that variable you specify the destination, like blog.example.com or app.example.com. The proxy will see that person A has requested blog.example.com and will route/proxy their request to the correct container.

View docker containers (located in /nhm-ala/docker-www) with `sudo docker container ls` and the same `sudo docker image ls` for images. /nhm-ala/docker-data is the data directory for docker (can become very large).

Our docker apps:
  * nginx-proxy run using `sudo docker-compose up -d`
  * resolver-docker run using `sudo docker-compose -f docker-compose.prod.yml up -d --build`


## Troubleshooting

If you create a database or a folder in the lighttpd web directory (on the data.gbif.no it is /gbif/www/) and restart the server, and you get a 403, you can `restorecon -Rv mydirectory` and it might(!) fix it. You could also try copying a folder which is working, and removing the contents.

# raspberrypi.local

A Raspberry Pi used for running an IPT for GBIF IPT training in remote areas with limited internet access. 