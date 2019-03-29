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
* [The GBIF.no resolver](https://data.gbif.no/resolver/)
* MySQL (for specify databases and some IPT datasets
* dwclean. Grabs data from MUSIT, cleans it and delivers it to our IPT.

# archive.gbif.no

Virtual machine running RHEL 7.3, provided by USIT. 

* Automatic data archiving archive.gbif.no
* ALA sandbox (not yet installed) nhm-ala01.uio.no