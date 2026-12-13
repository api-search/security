---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vozora-io-account-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Account API
  slug: vozora-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-account-api-openapi.yml
- filename: vozora-io-backups-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Backups API
  slug: vozora-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-backups-api-openapi.yml
- filename: vozora-io-billing-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Billing API
  slug: vozora-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-billing-api-openapi.yml
- filename: vozora-io-buckets-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Buckets API
  slug: vozora-io-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-buckets-api-openapi.yml
- filename: vozora-io-dns-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Dns API
  slug: vozora-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-dns-api-openapi.yml
- filename: vozora-io-firewall-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewall API
  slug: vozora-io-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewall-api-openapi.yml
- filename: vozora-io-firewalls-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewalls API
  slug: vozora-io-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewalls-api-openapi.yml
- filename: vozora-io-images-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Images API
  slug: vozora-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-images-api-openapi.yml
- filename: vozora-io-networks-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Networks API
  slug: vozora-io-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-networks-api-openapi.yml
- filename: vozora-io-plans-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Plans API
  slug: vozora-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-plans-api-openapi.yml
- filename: vozora-io-servers-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Servers API
  slug: vozora-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-servers-api-openapi.yml
- filename: vozora-io-snapshots-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Snapshots API
  slug: vozora-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-snapshots-api-openapi.yml
- filename: vozora-io-ssh-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Ssh API
  slug: vozora-io-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-ssh-api-openapi.yml
- filename: vozora-io-storage-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Storage API
  slug: vozora-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-storage-api-openapi.yml
- filename: vozora-io-volumes-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Volumes API
  slug: vozora-io-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-volumes-api-openapi.yml
auth_types: []
description: Authentication schemes as published on Vozora documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Bankside Technology Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bankside Technology Ltd declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bankside Technology Ltd
provider_slug: vozora-io
scheme_count: 1
schemes:
- evidence: 'auth = ( -H "Authorization: Bearer $VOZORA_API_KEY " -H "Content-Type: application/json" )'
  header: Authorization
  how_to_obtain: Create an API key in the Vozora dashboard (see “You need a key with servers:read , servers:write and ssh_keys:write ( how to make one )”).
  location: header
  name: Bearer
  type: http-bearer
slug: vozora-io-authentication
source_filename: vozora-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vozora.io/docs/api/quickstart
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vozora.io/docs/api/quickstart\nsources:\n- https://www.vozora.io/docs/api/quickstart\n- https://www.vozora.io/docs/getting-started\ndescription: Authentication schemes as published on Vozora documentation\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'auth = ( -H \"Authorization: Bearer $VOZORA_API_KEY \" -H \"Content-Type: application/json\" )'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Vozora dashboard (see “You need a key with servers:read , servers:write and ssh_keys:write ( how to\n    make one )”).\ndocs: https://www.vozora.io/docs/api/quickstart\n"
source_yaml_url: https://artifacts.apis.io/vozora-io/authentication/vozora-io-authentication.yml
summary_line: 1 scheme
tags:
- Hosting
- VPS
- United Kingdom
- Cloud
- Infrastructure
---
