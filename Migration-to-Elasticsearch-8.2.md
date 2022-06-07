During Q2 2022 the project has identified tasks needed to update the service to use Elasticsearch version 8.2, and to migrate existing data.

**WARNING!!!** At the time of writing the code base does **NOT** support Elasticsearch 8.2. When the code base has been updated, this warning notice will be removed. Until then no update and migration cannot be performed.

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





