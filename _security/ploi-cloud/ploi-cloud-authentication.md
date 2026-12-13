---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ploi-cloud-openapi-generated.yml
  format: yaml
  label: Ploi Cloud API
  slug: ploi-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ploi-cloud/openapi/_ae-authored/ploi-cloud-openapi-generated.yml
auth_types: []
description: Authentication methods documented for Ploi Cloud
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ploi Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ploi Cloud declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ploi Cloud
provider_slug: ploi-cloud
scheme_count: 2
schemes:
- evidence: Ploi Cloud allows you to protect your application with HTTP basic authentication.
  header: Authorization
  how_to_obtain: Enter a username and password in the Security tab of your application settings in the Ploi Cloud dashboard and deploy the application. The credentials are stored by Ploi Cloud and used for HTTP Basic authentication.
  location: header
  name: Basic authentication
  type: http-basic
- evidence: All API requests must include a valid Bearer token.
  header: Authorization
  how_to_obtain: Navigate to Settings in your user menu, click on API keys, create a new key, and copy the generated token. Include it in the Authorization header as "Bearer YOUR_API_TOKEN".
  location: header
  name: OAuth2 Bearer token
  type: http-bearer
slug: ploi-cloud-authentication
source_filename: ploi-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://ploi.cloud/documentation/security/basic-authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ploi.cloud/documentation/security/basic-authentication\nsources:\n- https://ploi.cloud/documentation/security/basic-authentication\n- https://ploi.cloud/documentation/api/api-authentication\n- https://ploi.cloud/documentation/getting-started\n- https://ploi.cloud/documentation/getting-started/quick-start\ndescription: Authentication methods documented for Ploi Cloud\nschemes:\n- type: http-basic\n  name: Basic authentication\n  evidence: Ploi Cloud allows you to protect your application with HTTP basic authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Enter a username and password in the Security tab of your application settings in the Ploi Cloud dashboard and deploy the application.\n    The credentials are stored by Ploi Cloud and used for HTTP Basic authentication.\n- type: http-bearer\n  name: OAuth2 Bearer token\n  evidence: All API requests\
  \ must include a valid Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Navigate to Settings in your user menu, click on API keys, create a new key, and copy the generated token. Include it in the\n    Authorization header as \"Bearer YOUR_API_TOKEN\".\ndocs: https://ploi.cloud/documentation/security/basic-authentication\n"
source_yaml_url: https://artifacts.apis.io/ploi-cloud/authentication/ploi-cloud-authentication.yml
summary_line: 2 schemes
tags:
- Cloud
- Hosting
- GDPR
- European
- Developers
---
