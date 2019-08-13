While most data is published through various [IPT] instances, we also use the GBIF API to publish DwC-A files created using other tools.

## endpoint.py

endpoint.py is a simple tool for interacting with the GBIF registry API through the command line:

> $ endpoint.py b124e1e0-4755-430f-9eab-894f25a9b59c # Shows all endpoints
>
> $ endpoint.py -w b124e1e0-4755-430f-9eab-894f25a9b59c # Wipes the dataset's endpoints
>
> $ endpoint.py -d "An endpoint" -e https://data.gbif.no/dwca.zip b124e1e0-4755-430f-9eab-894f25a9b59c # Adds a new endpoint to a dataset
>
> $ endpoint.py -c b124e1e0-4755-430f-9eab-894f25a9b59c # Request a crawl

The username and password can be set using the command line switches `-u` and `-p` or using the environment variables `GBIF_USERNAME` and `GBIF_PASSWORD`.

Note: endpoint.py does not seem to be present in github or on any of the GBIF.no servers (Aug 2019)