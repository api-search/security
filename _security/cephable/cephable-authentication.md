---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cephable-agent-api-openapi.yml
  format: yaml
  label: Cephable Agent API
  slug: cephable-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-agent-api-openapi.yml
- filename: cephable-authentication-api-openapi.yml
  format: yaml
  label: Cephable Authentication API
  slug: cephable-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-authentication-api-openapi.yml
- filename: cephable-clientapplication-api-openapi.yml
  format: yaml
  label: Cephable Client Application API
  slug: cephable-clientapplication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientapplication-api-openapi.yml
- filename: cephable-clientonboarding-api-openapi.yml
  format: yaml
  label: Cephable Client Onboarding API
  slug: cephable-clientonboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientonboarding-api-openapi.yml
- filename: cephable-config-api-openapi.yml
  format: yaml
  label: Cephable Config API
  slug: cephable-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-config-api-openapi.yml
- filename: cephable-device-api-openapi.yml
  format: yaml
  label: Cephable Device API
  slug: cephable-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-device-api-openapi.yml
- filename: cephable-devicecommand-api-openapi.yml
  format: yaml
  label: Cephable Device Command API
  slug: cephable-devicecommand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-devicecommand-api-openapi.yml
- filename: cephable-deviceprofile-api-openapi.yml
  format: yaml
  label: Cephable Device Profile API
  slug: cephable-deviceprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-deviceprofile-api-openapi.yml
- filename: cephable-license-api-openapi.yml
  format: yaml
  label: Cephable License API
  slug: cephable-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-license-api-openapi.yml
- filename: cephable-mcpserver-api-openapi.yml
  format: yaml
  label: Cephable MCP Server API
  slug: cephable-mcpserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-mcpserver-api-openapi.yml
- filename: cephable-modelreference-api-openapi.yml
  format: yaml
  label: Cephable Model Reference API
  slug: cephable-modelreference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-modelreference-api-openapi.yml
- filename: cephable-organization-api-openapi.yml
  format: yaml
  label: Cephable Organization API
  slug: cephable-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organization-api-openapi.yml
- filename: cephable-organizationscim-api-openapi.yml
  format: yaml
  label: Cephable Organization SCIM API
  slug: cephable-organizationscim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organizationscim-api-openapi.yml
- filename: cephable-scim-api-openapi.yml
  format: yaml
  label: Cephable SCIM API
  slug: cephable-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scim-api-openapi.yml
- filename: cephable-scope-api-openapi.yml
  format: yaml
  label: Cephable Scope API
  slug: cephable-scope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scope-api-openapi.yml
- filename: cephable-skill-api-openapi.yml
  format: yaml
  label: Cephable Skill API
  slug: cephable-skill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-skill-api-openapi.yml
- filename: cephable-systemnotifications-api-openapi.yml
  format: yaml
  label: Cephable System Notifications API
  slug: cephable-systemnotifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-systemnotifications-api-openapi.yml
- filename: cephable-user-api-openapi.yml
  format: yaml
  label: Cephable User API
  slug: cephable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-user-api-openapi.yml
- filename: cephable-health-check-api-openapi.yml
  format: yaml
  label: Cephable Health Check API
  slug: cephable-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-health-check-api-openapi.yml
auth_types: []
description: Authentication schemes for Cephable API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cephable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cephable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cephable
provider_slug: cephable
scheme_count: 2
schemes:
- authorize_url: https://services.cephable.com/signin?client_id={CLIENT_ID}&redirect_uri={REDIRECT_URI}&response_type=code
  evidence: Authenticate your users with Cephable using the OAuth 2.0 Authorization Code flow.
  flows:
  - authorization_code
  how_to_obtain: Sign in to the Cephable Portal, create or open a project, and copy your Client ID, Client Secret, and Device Type ID.
  name: OAuth 2.0 Authorization Code
  type: oauth2
- evidence: 'Add the token to the `Authorization` header of every API request:'
  header: Authorization
  location: header
  name: Bearer token
  token_url: https://services.cephable.com/signin/token?grant_type=code&code={code}&client_id={CLIENT_ID}&redirect_uri={REDIRECT_URI}
  type: http-bearer
slug: cephable-authentication
source_filename: cephable-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.cephable.com/docs/api-reference/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.cephable.com/docs/api-reference/authentication.md\nsources:\n- https://developers.cephable.com/docs/api-reference/authentication.md\n- https://help.cephable.com/docs/troubleshooting/signing-in\n- https://cephable.com/token-roi/\n- https://developers.cephable.com/docs/getting-started.md\ndescription: Authentication schemes for Cephable API\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Authorization Code\n  evidence: Authenticate your users with Cephable using the OAuth 2.0 Authorization Code flow.\n  flows:\n  - authorization_code\n  authorize_url: https://services.cephable.com/signin?client_id={CLIENT_ID}&redirect_uri={REDIRECT_URI}&response_type=code\n  how_to_obtain: Sign in to the Cephable Portal, create or open a project, and copy your Client ID, Client Secret, and Device Type ID.\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Add the token to the\
  \ `Authorization` header of every API request:'\n  location: header\n  header: Authorization\n  token_url: https://services.cephable.com/signin/token?grant_type=code&code={code}&client_id={CLIENT_ID}&redirect_uri={REDIRECT_URI}\ndocs: https://developers.cephable.com/docs/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/cephable/authentication/cephable-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Productivity
- On-Device
- Automation
---
