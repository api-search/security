---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cloudonix-v1-openapi.yml
  format: yaml
  label: Cloudonix V1 API
  slug: cloudonix-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudonix/openapi/_original/cloudonix-v1-openapi.yml
auth_types: []
description: Authentication & Authorization
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cloudonix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cloudonix declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cloudonix
provider_slug: cloudonix
scheme_count: 1
schemes:
- evidence: The Cloudonix REST API supports authorization and authentication using on API keys that are attached to each HTTP request using the Authorization HTTP header with RFC 6750 Bearer tokens.
  header: Authorization
  how_to_obtain: Create an API key via the API Keys REST API endpoints (e.g., POST /keys) or through the OPBX UI; the key is a string of 34 characters starting with "XI" for Cloudonix Core or starts with "opbxk_" for OPBX.
  location: header
  name: API Key
  type: http-bearer
slug: cloudonix-authentication
source_filename: cloudonix-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.cloudonix.com/Documentation/apiWorkflow/authorizationAndAuthentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.cloudonix.com/Documentation/apiWorkflow/authorizationAndAuthentication\nsources:\n- https://developers.cloudonix.com/Documentation/apiWorkflow/authorizationAndAuthentication\n- https://developers.cloudonix.com/opbx/modules/api-keys\n- https://developers.cloudonix.com/opbx/modules/auth0-syndicated-auth\n- https://developers.cloudonix.com/opbx/data-models/models/api-access\ndescription: Authentication & Authorization\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: The Cloudonix REST API supports authorization and authentication using on API keys that are attached to each HTTP request using the\n    Authorization HTTP header with RFC 6750 Bearer tokens.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key via the API Keys REST API endpoints (e.g., POST /keys) or through the OPBX UI; the key is a string of 34 characters\n \
  \   starting with \"XI\" for Cloudonix Core or starts with \"opbxk_\" for OPBX.\nnote: No OAuth2, API key, or other authentication schemes are documented beyond the Bearer token API key method.\ndocs: https://developers.cloudonix.com/Documentation/apiWorkflow/authorizationAndAuthentication\n"
source_yaml_url: https://artifacts.apis.io/cloudonix/authentication/cloudonix-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telephony
- Artificial Intelligence
- Voice
- Platform
---
