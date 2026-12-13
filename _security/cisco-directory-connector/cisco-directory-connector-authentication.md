---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cisco-directory-connector-groups-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector Groups API
  slug: cisco-directory-connector-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-groups-api-openapi.yml
- filename: cisco-directory-connector-organizations-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector Organizations API
  slug: cisco-directory-connector-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-organizations-api-openapi.yml
- filename: cisco-directory-connector-people-api-openapi.yml
  format: yaml
  label: Cisco Directory Connector People API
  slug: cisco-directory-connector-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-directory-connector/openapi/cisco-directory-connector-people-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Cisco Directory Connector Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cisco Directory Connector secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Cisco Directory Connector
provider_slug: cisco-directory-connector
scheme_count: 1
schemes:
- bearerFormat: OAuth2-Access-Token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/cisco-directory-connector-groups-api-openapi.yml
  - openapi/cisco-directory-connector-organizations-api-openapi.yml
  - openapi/cisco-directory-connector-people-api-openapi.yml
  type: http
slug: cisco-directory-connector-authentication
source_filename: cisco-directory-connector-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/cisco-directory-connector-groups-api-openapi.yml, openapi/cisco-directory-connector-organizations-api-openapi.yml,\n  openapi/cisco-directory-connector-people-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: OAuth2-Access-Token\n  sources:\n  - openapi/cisco-directory-connector-groups-api-openapi.yml\n  - openapi/cisco-directory-connector-organizations-api-openapi.yml\n  - openapi/cisco-directory-connector-people-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cisco-directory-connector/authentication/cisco-directory-connector-authentication.yml
summary_line: http · 1 scheme
tags:
- Active Directory
- Directory
- Enterprise
- Identity and Access Management
- LDAP
- Provisioning
- SCIM
- Synchronization
---
