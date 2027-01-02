---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vermillio-openapi-generated.yml
  format: yaml
  label: Vermillio API
  slug: vermillio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vermillio/openapi/_ae-authored/vermillio-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vermillio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vermillio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vermillio
provider_slug: vermillio
scheme_count: 1
schemes:
- evidence: When a developer licenses content through the Vermillio Platform, client credentials are provided. Client credentials consist of a client_id and client_secret which are used in an OAuth 2 Authorization Code Flow to acquire an access_token. All requests to Vermillio Endpoints require a valid access_token passed via the Authorization header as a bearer token.
  flows:
  - client_credentials
  how_to_obtain: client_id and client_secret provided by Vermillio
  name: OAuth2 Client Credentials
  token_url: https://auth.cloud.vermill.io/oauth2/token
  type: oauth2
slug: vermillio-authentication
source_filename: vermillio-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vermill.io/sdk/authentication.html
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.vermill.io/sdk/authentication.html\nsources:\n- https://docs.vermill.io/sdk/authentication.html\n- https://docs.vermill.io/sdk/getting-started.html\n- https://docs.vermill.io/guardrails/getting-started.html\n- https://docs.vermill.io/music/getting-started.html\ndescription: Authentication\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: When a developer licenses content through the Vermillio Platform, client credentials are provided. Client credentials consist of a\n    client_id and client_secret which are used in an OAuth 2 Authorization Code Flow to acquire an access_token. All requests to Vermillio Endpoints\n    require a valid access_token passed via the Authorization header as a bearer token.\n  flows:\n  - client_credentials\n  token_url: https://auth.cloud.vermill.io/oauth2/token\n  how_to_obtain: client_id and client_secret provided\
  \ by Vermillio\ndocs: https://docs.vermill.io/sdk/authentication.html\n"
source_yaml_url: https://artifacts.apis.io/vermillio/authentication/vermillio-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- TrustLayer
- Intellectual Property
- Content Protection
---
