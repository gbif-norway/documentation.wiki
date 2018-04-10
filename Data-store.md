We're currently moving towards a simpler data storage architecture – a "canonical" data store and a queryable document store.

## Data store (notes to be expanded upon)

- dwc (DwC terms, for speed and IPT access)
- annotations
- auxiliary

## TODO 

* Write something about the decision to move in this direction – what are the downsides, why is this still better than what we used to do
* UUIDs ("occurrenceIDs") as database keys – why it's a bad idea and why we still do it
* Adding new datasets, how updates are handled, how simple versioning of records is used to purge deleted records from the IPT export but not the resolver
* Data from other (Norwegian) nodes
* Troubleshooting/FAQ
