---
anonymous_access: false
api_key_in: []
api_specs:
- filename: catalytic-openapi-generated.yml
  format: yaml
  label: Catalytic API
  slug: catalytic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalytic/openapi/_ae-authored/catalytic-openapi-generated.yml
auth_types: []
description: 'PagerDuty supports two authentication mechanisms: API token authentication via an Authorization header, and OAuth 2.0 (Authorization Code Grant) for both Classic User OAuth and Scoped OAuth.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Catalytic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Catalytic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Catalytic
provider_slug: catalytic
scheme_count: 2
schemes:
- evidence: 'Tokens should be sent in the request as part of an Authorization header, using this format: Authorization: Token token=y_NbAkKc66ryYTWUXYEu'
  header: Authorization
  how_to_obtain: Generate an account or user API token in the PagerDuty web UI (account administrators can generate account tokens; users with Advanced Permissions can generate user tokens).
  location: header
  name: API Token
  type: http-bearer
- authorize_url: https://identity.pagerduty.com/oauth/authorize
  evidence: Both Classic User OAuth and Scoped OAuth obtain user tokens with the same flow — OAuth 2.0's Authorization Code Grant, using the PKCE extension.
  flows:
  - authorization_code
  how_to_obtain: Register a PagerDuty App with either Classic User OAuth or Scoped OAuth functionality to obtain a client_id (and client_secret for confidential clients). Then direct the user to the Authorization Endpoint to obtain an authorization code and exchange it at the Token Endpoint.
  name: OAuth 2.0 Authorization Code Grant
  type: oauth2
slug: catalytic-authentication
source_filename: catalytic-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pagerduty.com/developer/oauth-functionality
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pagerduty.com/developer/oauth-functionality\nsources:\n- https://docs.pagerduty.com/developer/oauth-functionality\n- https://docs.pagerduty.com/developer/authentication\n- https://docs.pagerduty.com/integrations/apps/scoped-oauth-apps\n- https://docs.pagerduty.com/integrations/servicenow-integration-guide/advanced-servicenow-configuration/servicenow-oauth-authentication\ndescription: 'PagerDuty supports two authentication mechanisms: API token authentication via an Authorization header, and OAuth 2.0 (Authorization\n  Code Grant) for both Classic User OAuth and Scoped OAuth.'\nschemes:\n- type: http-bearer\n  name: API Token\n  evidence: 'Tokens should be sent in the request as part of an Authorization header, using this format: Authorization: Token token=y_NbAkKc66ryYTWUXYEu'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an account or user\
  \ API token in the PagerDuty web UI (account administrators can generate account tokens; users with\n    Advanced Permissions can generate user tokens).\n- type: oauth2\n  name: OAuth 2.0 Authorization Code Grant\n  evidence: Both Classic User OAuth and Scoped OAuth obtain user tokens with the same flow — OAuth 2.0's Authorization Code Grant, using the PKCE\n    extension.\n  flows:\n  - authorization_code\n  authorize_url: https://identity.pagerduty.com/oauth/authorize\n  how_to_obtain: Register a PagerDuty App with either Classic User OAuth or Scoped OAuth functionality to obtain a client_id (and client_secret\n    for confidential clients). Then direct the user to the Authorization Endpoint to obtain an authorization code and exchange it at the Token\n    Endpoint.\ndocs: https://docs.pagerduty.com/developer/oauth-functionality\n"
source_yaml_url: https://artifacts.apis.io/catalytic/authentication/catalytic-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Automation
- Workflows
- Integration
- Incident Response
---
