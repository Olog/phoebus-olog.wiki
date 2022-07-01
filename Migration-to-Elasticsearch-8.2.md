During Q2 2022 the project has identified tasks needed to update the service to use Elasticsearch version 8.2, and to migrate existing data.

**WARNING!!!** Currently the code base does **NOT** support Elasticsearch 8.2. When the code base has been updated, this warning notice will be removed. Until then update and migration **cannot be performed**.

## Preparations
1. Install Elasticsearch version 8.2 on some host.
2. Edit the config/elasticsearch.yml file to add:
```
xpack.security.enabled: false
discovery.type: single-node
reindex.remote.whitelist: ["<source_host>:<source_port>"]
```
where ``<source_host>:<source_port>`` is the hostname and port for the Elasticsearch 6.8.4 instance.

3. Start Elasticsearch 8.2.
4. Install and start the (updated) Phoebus Olog service. This will create the required indices and document templates.

## Migration of indices
The migration of data depends on the Elasticsearch REST endpoints being available for a command line tool like ``curl``, or a browser add-on like ``Postman``. This applies to both the source (Elasticsearch 6.8.4) and the target (Elasticsearch 8.2). The Phoebus Olog service is not involved in the data migration process.

During the migration process no other clients/services should be connected to the Elasticsearch source and target instances.

Use the following ``curl`` commands to migrate Phoebus Olog indices:

```
curl -H 'Content-Type: application/json' -XPOST http://<target_host>:<target_port>/_reindex?pretty -d'
{
  "source": {
    "remote" : { "host" : "http://<source_host>:<source_port>" },
    "index": "olog_logbooks"
  },
  "dest": {
    "index": "olog_logbooks"
  }
}'

curl -H 'Content-Type: application/json' -XPOST http://<target_host>:<target_port>/_reindex?pretty -d'
{
  "source": {
    "remote" : { "host" : "http://<source_host>:<source_port>" },
    "index": "olog_tags"
  },
  "dest": {
    "index": "olog_tags"
  }
}'

curl -H 'Content-Type: application/json' -XPOST http://<target_host>:<target_port>/_reindex?pretty -d'
{
  "source": {
    "remote" : { "host" : "http://<source_host>:<source_port>" },
    "index": "olog_properties"
  },
  "dest": {
    "index": "olog_properties"
  }
}'

curl -H 'Content-Type: application/json' -XPOST http://<target_host>:<target_port>/_reindex?pretty -d'
{
  "source": {
    "remote" : { "host" : "http://<source_host>:<source_port>" },
    "index": "olog_logs"
  },
  "dest": {
    "index": "olog_logs"
  }
}'
```

The ``olog_sequence`` index is migrated like so:

1. Execute a POST request to the source host to force and update of the sequence number:
```
>curl -X POST -H "Content-Type: application/json" \
-d '{"0":"class org.elasticsearch.common.xcontent.XContentType"}' \
http://<source_host>:<source_port>/olog_sedquence/olog_sequence/id
```
The response should be something like:
```
{"_index":"olog_sequence","_type":"olog_sequence","_id":"id","_version":168,"result":"updated","_shards":{"total":2,"successful":1,"failed":0},"_seq_no":172,"_primary_term":33}
```
Here the value of "_version" is the current highest sequence number, in the following referred to as ``max_id``.
2. In order to update the ``olog_sequence`` index on the target host to reflect ``max_id``, execute a script like:
```
#!/bin/bash

i=1

while [ $i -le $1 ]
do
    echo $i of $1
    timestamp=`date +%s.%N`
    data='{"createDate":'$timestamp'}'
    curl -X POST -H 'Content-Type: application/json' http://<target_host>:<target_port>/olog_sequence/_doc?refresh=true -d ''"$data"'' > /dev/null 2>&1
    i=`expr $i + 1`
done
``` 
Here $1 is the first argument to the script, and must have the value ``max_id + 1``. **NOTE:** On Mac OS the ``date`` command will not return a timestamp on the required format. Use ``gdate`` instead, which can be installed through ``brew install gnu-time`` or ``brew install coreutils``.

**NOTE:** The ``olog_sequence`` index **must** be up-to-date before new log entries are added through the Phoebus Olog service.






