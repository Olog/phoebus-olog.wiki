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







