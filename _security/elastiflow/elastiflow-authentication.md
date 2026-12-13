---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elastiflow-openapi-generated.yml
  format: yaml
  label: ElastiFlow API
  slug: elastiflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastiflow/openapi/_ae-authored/elastiflow-openapi-generated.yml
auth_types: []
description: Authentication methods documented for ElastiFlow components.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ElastiFlow Authentication
name_suffix: Authentication
oauth_flows: []
overview: ElastiFlow declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ElastiFlow
provider_slug: elastiflow
scheme_count: 3
schemes:
- evidence: Ensure that EF_OUTPUT_ELASTICSEARCH_USERNAME or EF_OUTPUT_ELASTICSEARCH_PASSWORD has been entered correctly.
  header: Authorization
  how_to_obtain: Set the environment variables EF_OUTPUT_ELASTICSEARCH_USERNAME and EF_OUTPUT_ELASTICSEARCH_PASSWORD.
  location: header
  name: Elasticsearch username/password
  type: http-basic
- evidence: Auth Sig V4 can be used to connect to Amazon OpenSearch serverless.
  how_to_obtain: Set EF_OUTPUT_OPENSEARCH_AWS_ACCESS_KEY, EF_OUTPUT_OPENSEARCH_AWS_SECRET_KEY, and EF_OUTPUT_OPENSEARCH_AWS_REGION.
  name: OpenSearch AWS Signature V4
  type: other
- evidence: The directory of the listener credential files is specified by EF_INPUT_TRAP_LISTENER_CREDENTIALS_DIRECTORY_PATH.
  how_to_obtain: Create a YAML credential file with username, authentication_protocol, authentication_passphrase, privacy_protocol, privacy_passphrase, and authoritative_engine_id.
  name: SNMP v3 trap credentials
  type: other
slug: elastiflow-authentication
source_filename: elastiflow-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.elastiflow.com/additional-resources-reference-articles/faq/elasticsearch_auth_fail.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.elastiflow.com/additional-resources-reference-articles/faq/elasticsearch_auth_fail.md\nsources:\n- https://docs.elastiflow.com/additional-resources-reference-articles/faq/elasticsearch_auth_fail.md\n- https://docs.elastiflow.com/trapcoll/configuration/receiving-traps/credentials.md\n- https://docs.elastiflow.com/trapcoll/configuration/receiving-traps/credentials/credentials_encryption.md\n- https://docs.elastiflow.com/additional-resources-reference-articles/faq/auth_sigv4.md\ndescription: Authentication methods documented for ElastiFlow components.\nschemes:\n- type: http-basic\n  name: Elasticsearch username/password\n  evidence: Ensure that EF_OUTPUT_ELASTICSEARCH_USERNAME or EF_OUTPUT_ELASTICSEARCH_PASSWORD has been entered correctly.\n  location: header\n  header: Authorization\n  how_to_obtain: Set the environment variables EF_OUTPUT_ELASTICSEARCH_USERNAME and\
  \ EF_OUTPUT_ELASTICSEARCH_PASSWORD.\n- type: other\n  name: OpenSearch AWS Signature V4\n  evidence: Auth Sig V4 can be used to connect to Amazon OpenSearch serverless.\n  how_to_obtain: Set EF_OUTPUT_OPENSEARCH_AWS_ACCESS_KEY, EF_OUTPUT_OPENSEARCH_AWS_SECRET_KEY, and EF_OUTPUT_OPENSEARCH_AWS_REGION.\n- type: other\n  name: SNMP v3 trap credentials\n  evidence: The directory of the listener credential files is specified by EF_INPUT_TRAP_LISTENER_CREDENTIALS_DIRECTORY_PATH.\n  how_to_obtain: Create a YAML credential file with username, authentication_protocol, authentication_passphrase, privacy_protocol, privacy_passphrase,\n    and authoritative_engine_id.\ndocs: https://docs.elastiflow.com/additional-resources-reference-articles/faq/elasticsearch_auth_fail.md\n"
source_yaml_url: https://artifacts.apis.io/elastiflow/authentication/elastiflow-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Observability
- Networks
- Security
- Analytics
---
