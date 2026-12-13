---
anonymous_access: false
api_key_in: []
api_specs:
- filename: celonis-deutschland-openapi-generated.yml
  format: yaml
  label: Celonis Deutschland API
  slug: celonis-deutschland-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celonis-deutschland/openapi/_ae-authored/celonis-deutschland-openapi-generated.yml
auth_types: []
description: Authentication methods for Celonis APIs as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Celonis Deutschland Authentication
name_suffix: Authentication
oauth_flows: []
overview: Celonis Deutschland declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Celonis Deutschland
provider_slug: celonis-deutschland
scheme_count: 2
schemes:
- authorize_url: https://<team>.<cluster>.celonis.cloud/oauth2/authorize
  evidence: The Celonis API uses Bearer Token Authentication to verify consumer access. The credentials must be sent in an Authorization header in the HTTP request.
  flows:
  - client_credentials
  - authorization_code
  header: Authorization
  how_to_obtain: Obtain an access token from the token endpoint (https://<team>.<cluster>.celonis.cloud/oauth2/token) using client credentials or authorization code flow.
  location: header
  name: OAuth2
  type: http-bearer
- evidence: request.Headers.Add("symbio-auth-token", "9bxgy988g6snz350m25n72yk01");
  header: symbio-auth-token
  how_to_obtain: Create a REST Authentication Token in the Celonis Process Management Database and use its value as the symbio-auth-token header.
  location: header
  name: symbio-auth-token
  type: apiKey
slug: celonis-deutschland-authentication
source_filename: celonis-deutschland-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.celonis.com/celonis-apis/auth.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.celonis.com/celonis-apis/auth.md\nsources:\n- https://developer.celonis.com/celonis-apis/auth.md\n- https://developer.celonis.com/celonis-apis/migrating-to-oauth.md\n- https://developer.celonis.com/cpm/developer/rest-api/how-to/rest-symbio-auth-token-client-temp-example-documentation/rest-symbio-auth-token-client-temp-example-documentation.md\ndescription: Authentication methods for Celonis APIs as documented.\nschemes:\n- type: http-bearer\n  name: OAuth2\n  evidence: The Celonis API uses Bearer Token Authentication to verify consumer access. The credentials must be sent in an Authorization header\n    in the HTTP request.\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  - authorization_code\n  authorize_url: https://<team>.<cluster>.celonis.cloud/oauth2/authorize\n  how_to_obtain: Obtain an access token from the token endpoint\
  \ (https://<team>.<cluster>.celonis.cloud/oauth2/token) using client credentials\n    or authorization code flow.\n- type: apiKey\n  name: symbio-auth-token\n  evidence: request.Headers.Add(\"symbio-auth-token\", \"9bxgy988g6snz350m25n72yk01\");\n  location: header\n  header: symbio-auth-token\n  how_to_obtain: Create a REST Authentication Token in the Celonis Process Management Database and use its value as the symbio-auth-token header.\ndocs: https://developer.celonis.com/celonis-apis/auth.md\n"
source_yaml_url: https://artifacts.apis.io/celonis-deutschland/authentication/celonis-deutschland-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Process Mining
- Data Integration
- Artificial Intelligence
---
