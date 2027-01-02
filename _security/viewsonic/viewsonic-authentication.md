---
anonymous_access: false
api_key_in: []
api_specs:
- filename: viewsonic-openapi-generated.yml
  format: yaml
  label: myViewBoard Open API
  slug: myviewboard-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsonic/openapi/_ae-authored/viewsonic-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ViewSonic Authentication
name_suffix: Authentication
oauth_flows: []
overview: ViewSonic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ViewSonic
provider_slug: viewsonic
scheme_count: 1
schemes:
- description: 'API Key (auth-mvbkey) Parameter Name: Authorization, in: header. Code samples send ''Authorization: bearer ************''. Every call also carries the Entity ID (entity_id query parameter on reads, entityId in write bodies).'
  format: bearer <API key>
  in: header
  name: auth-mvbkey
  parameter: Authorization
  privileges: 'An API key has full Open API rights: it can call every Open API endpoint, read and write, for its entity. Device writes act as the account that created the key, limited by that account''s admin role and the groups and devices it manages.'
  provisioning: 'Created in the myViewBoard Manager console: Settings > API Keys > Add API Key. The key will not be displayed again after this point.'
  scopes: none
  type: apiKey
slug: viewsonic-authentication
source_filename: viewsonic-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ViewSonic authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://myviewboard.com/mydashboard/dm/oapi-doc/\ndocs: https://www.viewsonic.com/solution/kb/en_US/other-manager-info/api-integration\nschemes:\n- name: auth-mvbkey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: \"bearer <API key>\"\n  description: \"API Key (auth-mvbkey) Parameter Name: Authorization, in: header. Code samples send 'Authorization: bearer ************'. Every call also carries the Entity ID (entity_id query parameter on reads, entityId in write bodies).\"\n  provisioning: \"Created in the myViewBoard Manager console: Settings > API Keys > Add API Key. The key will not be displayed again after this point.\"\n  privileges: \"An API key has full Open API rights: it can call every Open API endpoint, read and write, for its entity. Device writes act as the account that created the key, limited by that account's admin role and the groups and devices it manages.\"\
  \n  scopes: none\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/viewsonic/authentication/viewsonic-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Monitors
- Projectors
- Displays
- Hardware
- Education Technology
- Consumer Electronics
---
