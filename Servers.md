Most of the gbif.no services run on a pair of virtual servers – nhmbif and nhm-ala01.

# nhmbif (data.gbif.no)

Virtual machine running RHEL 7.3.

## Services

The following services are provided on nhmbif:

* [Dataset portals](https://data.gbif.no/datasets/)
* [Annotation & transcriptions (dugnad)](https://data.gbif.no/dugnad/)
* [A simple geolocation service](https://data.gbif.no/kart/)
* [DwCexcel](https://data.gbif.no/dwcexcel/)
* [Norwegian GBIF data from nodes outside Norway](https://data.gbif.no/repatriated/)
* [GBIF.no's IPT instance](https://data.gbif.no/ipt/)
* [GBIF.no's sandbox IPT](https://data.gbif.no/ipt-sandbox/)
* [The GBIF.no resolver](https://data.gbif.no/resolver/)
* MySQL (for specify databases and some IPT datasets
* dwclean. Grabs data from MUSIT, cleans it and delivers it to our IPT.
* sgraf (???)
* nhm2.uio.no

This list is incomplete in regards to the many services running on nhm2.uio.no.

# nhm-ala01 (archive.gbif.no)

* Automatic data archiving
* ALA sandbox

# data.gbif.uio.no

Newly commissioned VM. A new home for all of the GBIF-related services currently running on nhmbif.