During Q2 2022 the project has identified tasks needed to update the service to use Elasticsearch version 8.2. This page outlines these tasks to help sites to update and migrate existing data.

## Migration process
1. Install Elasticsearch version 8.2 on some host.
2. Edit the config/elasticsearch.yml file to add:
``
xpack.security.enabled: false
discovery.type: single-node
reindex.remote.whitelist: ["<source_host>:<source_port>"]
`` 

