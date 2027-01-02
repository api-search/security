---
anonymous_access: false
api_key_in: []
api_specs:
- filename: google-cloud-datastream-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Cloud Datastream Projects API
  slug: google-cloud-datastream-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-projects-api-openapi.yml
- filename: google-cloud-datastream-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Operations API
  slug: google-cloud-datastream-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-operations-api-openapi.yml
- filename: google-cloud-datastream-streams-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Streams API
  slug: google-cloud-datastream-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-streams-api-openapi.yml
- filename: google-cloud-datastream-connection-profiles-api-openapi.yml
  format: yaml
  label: Google Cloud Datastream Connection Profiles API
  slug: google-cloud-datastream-connection-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-datastream/openapi/google-cloud-datastream-connection-profiles-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Google Cloud Datastream Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Google Cloud Datastream secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Google Cloud Datastream
provider_slug: google-cloud-datastream
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  sources:
  - openapi/google-cloud-datastream-openapi.yml
  type: oauth2
slug: google-cloud-datastream-authentication
source_filename: google-cloud-datastream-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/google-cloud-datastream-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n    scopes: 1\n  sources:\n  - openapi/google-cloud-datastream-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-datastream/authentication/google-cloud-datastream-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Change Data Capture
- Data Replication
- Google Cloud
- Streaming
- MCP
- Database
---
