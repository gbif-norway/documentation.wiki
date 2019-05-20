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
* dwclean. Grabs data from MUSIT, cleans it and delivers it to our IPT.
    * This occurs nightly with a cronjob. `sudo crontab -ls` shows /gbif/dwc/hax/musit-alt triggers it by calling /gbif/dwc/hax/musit and then /gbif/dwc/hax/musitsql. 
    * /gbif/dwc/hax/musit does the following: for every dataset that should get imported from MUSIT, curl + unzip the file, and then run /gbif/dwc/hax/kvern on each one. Added Apr 2019 - Also copies unzipped multimedia files to new folders
        * /gbif/dwc/hax/kvern runs /gbif/dwc/bin/dwclean (a cleaning script) and then copies the text file results of the cleaning script into new folders
    * /gbif/dwc/hax/musitsql runs /opt/bin/csvimport on each of the cleaned text files. Added Apr 2019 - Also runs /opt/bin/csvimport-multimedia which makes a multimedia database table
    * /opt/bin/csvimport adds the cleaned text file result into a database table

# archive.gbif.no

Virtual machine running RHEL 7.3, provided by USIT. 

* Automatic data archiving archive.gbif.no
* ALA sandbox (not yet installed) nhm-ala01.uio.no

## Troubleshooting

If you create a database or a folder in the lighttpd web directory (on the data.gbif.no it is /gbif/www/) and restart the server, and you get a 403, you can `restorecon -Rv mydirectory` and it might(!) fix it. You could also try copying a folder which is working, and removing the contents.

# raspberrypi.local

A Raspberry Pi used for running an IPT for GBIF IPT training in remote areas with limited internet access. 