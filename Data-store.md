Currently, data is stored in up to three places:

* TokyoCabinet for the old resolver's database
* Elasticsearch, indexed for fast querying
* MySQL (Actually MariaDB), for anything that needs to be accessed by the IPT
* PostgreSQL 11 for the new resolver. Note that IP tables don't exist on the OS, so check firewall-cmd --zone=public --add-port=5432/tcp --permanent and firewall-cmd --reload if there's a problem with access.

# Adding a new dataset

As long as a new dataset is added to one of the Norwegian IPTs, it should also show up in the resolver and the elasticsearch index eventually (assuming that it uses proper occurrenceIDs/eventIDs/etc).

To add a new dataset to the resolver and search index immediately, you can issue the following command:

`plzresolve -D <dataset uuid> -e -d /gbif/resolver-n/resolver.db <url or filename of darwin core archive>`