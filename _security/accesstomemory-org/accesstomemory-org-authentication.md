---
anonymous_access: false
api_key_in: []
api_specs:
- filename: accesstomemory-org-openapi-generated.yml
  format: yaml
  label: AtoM REST API
  slug: atom-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accesstomemory-org/openapi/_ae-authored/accesstomemory-org-openapi-generated.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AtoM (Access to Memory) Authentication
name_suffix: Authentication
oauth_flows: []
overview: AtoM (Access to Memory) secures its APIs with http and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AtoM (Access to Memory)
provider_slug: accesstomemory-org
scheme_count: 3
schemes:
- description: By default, the AtoM API uses basic HTTP authentication and cookies to give access to the data only to authenticated users.
  docs: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/#authentication
  header: Authorization
  in: header
  name: basicAuth
  scheme: basic
  type: http
- description: An API key value must be passed with each request to the API endpoints, or no response will be returned.
  docs: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/#generating-an-api-key-for-a-user
  header: REST-API-Key
  in: header
  name: apiKey
  provisioning: Admin > Users > edit user > Access control > REST API access key > (Re)generate API key
  type: apiKey
- applies_to: OAI-PMH repository (optional setting)
  description: AtoM can be set to require an API key for OAI-PMH harvesting requests.
  docs: https://www.accesstomemory.org/en/docs/2.10/user-manual/import-export/oai-pmh/
  in: header
  name: oaiApiKey
  type: apiKey
slug: accesstomemory-org-authentication
source_filename: accesstomemory-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/\ndocs: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/#authentication\nsummary: Each self-hosted AtoM installation authenticates REST API requests with HTTP Basic (the AtoM user email and password, after which a symfony session cookie is set) or with a REST-API-Key header carrying a key an administrator generates per user account. Keys are tied to a user account to keep a chain of custody; only administrators can (re)generate or delete them. The OAI-PMH repository can optionally be set to require an API key.\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  in: header\n  header: Authorization\n  description: By default, the AtoM API uses basic HTTP authentication and cookies to give access to the data only to authenticated users.\n  docs: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/#authentication\n\
  - name: apiKey\n  type: apiKey\n  in: header\n  header: REST-API-Key\n  description: An API key value must be passed with each request to the API endpoints, or no response will be returned.\n  provisioning: Admin > Users > edit user > Access control > REST API access key > (Re)generate API key\n  docs: https://www.accesstomemory.org/en/docs/2.10/dev-manual/api/api-intro/#generating-an-api-key-for-a-user\n- name: oaiApiKey\n  type: apiKey\n  in: header\n  applies_to: OAI-PMH repository (optional setting)\n  description: AtoM can be set to require an API key for OAI-PMH harvesting requests.\n  docs: https://www.accesstomemory.org/en/docs/2.10/user-manual/import-export/oai-pmh/\n"
source_yaml_url: https://artifacts.apis.io/accesstomemory-org/authentication/accesstomemory-org-authentication.yml
summary_line: http/apiKey · header REST-API-Key, oaiApiKey · 3 schemes
tags:
- Archives
- Archival Description
- Cultural Heritage
- Open Source
- OAI-PMH
- Digital Preservation
- Metadata
- Self-Hosted
---
