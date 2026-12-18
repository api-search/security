---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hebbian-robotics-cloud-management-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cloud management API
  slug: hebbian-robotics-cloud-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cloud-management-api-openapi.yml
- filename: hebbian-robotics-health-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Health API
  slug: hebbian-robotics-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-health-api-openapi.yml
- filename: hebbian-robotics-trace-archives-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Trace Archives API
  slug: hebbian-robotics-trace-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-trace-archives-api-openapi.yml
- filename: hebbian-robotics-version-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Version API
  slug: hebbian-robotics-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-version-api-openapi.yml
- filename: hebbian-robotics-account-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Account API
  slug: hebbian-robotics-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-account-api-openapi.yml
- filename: hebbian-robotics-cameras-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cameras API
  slug: hebbian-robotics-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cameras-api-openapi.yml
- filename: hebbian-robotics-client-timings-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Client Timings API
  slug: hebbian-robotics-client-timings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-client-timings-api-openapi.yml
- filename: hebbian-robotics-controllers-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Controllers API
  slug: hebbian-robotics-controllers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-controllers-api-openapi.yml
- filename: hebbian-robotics-fleet-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Fleet API
  slug: hebbian-robotics-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-fleet-api-openapi.yml
- filename: hebbian-robotics-robot-corrections-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Corrections API
  slug: hebbian-robotics-robot-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-corrections-api-openapi.yml
- filename: hebbian-robotics-robot-records-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Records API
  slug: hebbian-robotics-robot-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-records-api-openapi.yml
- filename: hebbian-robotics-robots-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robots API
  slug: hebbian-robotics-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robots-api-openapi.yml
- filename: hebbian-robotics-workspaces-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Workspaces API
  slug: hebbian-robotics-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-workspaces-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 9
method: searched
name: Hebbian Robotics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hebbian Robotics secures its APIs with http and apiKey across 9 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hebbian Robotics
provider_slug: hebbian-robotics
scheme_count: 9
schemes:
- description: Signed-in RUA account access token.
  name: accountBearer
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: An account API token with control permission.
  name: accountControl
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: Signed-in session or account API token with permission for this operation.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: An expiring publisher key for one local camera role on one controller group.
  name: cameraPublisher
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: Signed-in account with environment-wide administrator access.
  name: fleetAdministrator
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: Supabase account session with an explicit operator grant for this workspace and environment. Changes require an apply grant.
  name: fleetBearer
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: A group-scoped monitor or deploy credential. Only deploy credentials can reserve and release maintenance.
  name: fleetService
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-hosted-openapi.yml
  type: http
- description: Operator bearer credential. Sufficient for local storage or an authenticated gateway.
  name: management
  scheme: bearer
  sources:
  - openapi/hebbian-robotics-rua-server-openapi.yml
  type: http
- description: Required alongside the bearer at a PostgreSQL origin for apply and verify. The authority validates this single-use proof for the operator, group, operation and revision.
  in: header
  name: operatorProof
  parameter: X-Rua-Operator-Proof
  sources:
  - openapi/hebbian-robotics-rua-server-openapi.yml
  type: apiKey
slug: hebbian-robotics-authentication
source_filename: hebbian-robotics-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://github.com/Hebbian-Robotics/rua/blob/main/docs/cloud-quickstart.md\ndocs: https://github.com/Hebbian-Robotics/rua/blob/main/docs/cloud-quickstart.md\nderived_from:\n- openapi/hebbian-robotics-rua-hosted-openapi.yml\n- openapi/hebbian-robotics-rua-server-openapi.yml\nsummary:\n  types:\n  - http\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: accountBearer\n  type: http\n  scheme: bearer\n  description: Signed-in RUA account access token.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: accountControl\n  type: http\n  scheme: bearer\n  description: An account API token with control permission.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Signed-in session or account API token with permission for this operation.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: cameraPublisher\n\
  \  type: http\n  scheme: bearer\n  description: An expiring publisher key for one local camera role on one controller group.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: fleetAdministrator\n  type: http\n  scheme: bearer\n  description: Signed-in account with environment-wide administrator access.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: fleetBearer\n  type: http\n  scheme: bearer\n  description: Supabase account session with an explicit operator grant for this workspace and environment. Changes require an apply grant.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: fleetService\n  type: http\n  scheme: bearer\n  description: A group-scoped monitor or deploy credential. Only deploy credentials can reserve and release maintenance.\n  sources:\n  - openapi/hebbian-robotics-rua-hosted-openapi.yml\n- name: management\n  type: http\n  scheme: bearer\n  description: Operator bearer credential. Sufficient\
  \ for local storage or an authenticated gateway.\n  sources:\n  - openapi/hebbian-robotics-rua-server-openapi.yml\n- name: operatorProof\n  type: apiKey\n  in: header\n  parameter: X-Rua-Operator-Proof\n  description: Required alongside the bearer at a PostgreSQL origin for apply and verify. The authority validates this single-use proof for the operator, group, operation and revision.\n  sources:\n  - openapi/hebbian-robotics-rua-server-openapi.yml\nflows:\n- name: CLI browser sign-in\n  description: rua auth login starts sign-in and the user approves CLI access in the browser. The CLI reads the production profile from https://app.hebbianrobotics.com by default; the origin must serve\n    /rua-cloud.json with apiUrl and clientId (RUA Cloud uses an authUrl field for its hosted provider; a gateway can publish oidcIssuer instead).\n- name: Gateway OIDC\n  description: A gateway using another OpenID Connect provider registers a public native client with callback http://127.0.0.1:8764/oauth/callback;\
  \ the provider must advertise S256 PKCE, the none token\n    endpoint authentication method and issuer identification. scopes defaults to openid and offline_access.\n- name: Account API tokens\n  description: Created with rua auth keys create --label ... --scope read|control; the secret is printed once, list returns metadata only, tokens expire after 90 days and follow current workspace permissions.\n    Use as RUA_API_TOKEN.\nnotes:\n- A token is only sent over HTTPS or to a loopback address (cli/README.md).\n- The local self-hosted server at http://127.0.0.1:8792 needs no sign-in.\ndocs_additional:\n- https://github.com/Hebbian-Robotics/rua/blob/main/cli/README.md\n"
source_yaml_url: https://artifacts.apis.io/hebbian-robotics/authentication/hebbian-robotics-authentication.yml
summary_line: http/apiKey · 9 schemes
tags:
- Company
- Robotics
- Artificial Intelligence
- AI Agents
- Physical AI
- Robot Control
- Machine Learning
- Open Source
- Y Combinator
---
