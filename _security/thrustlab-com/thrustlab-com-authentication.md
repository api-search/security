---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thrustlab-com-airfoils-api-openapi.yml
  format: yaml
  label: ThrustLab Airfoils API
  slug: thrustlab-com-airfoils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-airfoils-api-openapi.yml
- filename: thrustlab-com-component-analyses-api-openapi.yml
  format: yaml
  label: ThrustLab Component Analyses API
  slug: thrustlab-com-component-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-component-analyses-api-openapi.yml
- filename: thrustlab-com-components-api-openapi.yml
  format: yaml
  label: ThrustLab Components API
  slug: thrustlab-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-components-api-openapi.yml
- filename: thrustlab-com-compute-units-api-openapi.yml
  format: yaml
  label: ThrustLab Compute Units API
  slug: thrustlab-com-compute-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-compute-units-api-openapi.yml
- filename: thrustlab-com-dynamic-simulations-api-openapi.yml
  format: yaml
  label: ThrustLab Dynamic Simulations API
  slug: thrustlab-com-dynamic-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-dynamic-simulations-api-openapi.yml
- filename: thrustlab-com-events-api-openapi.yml
  format: yaml
  label: ThrustLab Events API
  slug: thrustlab-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-events-api-openapi.yml
- filename: thrustlab-com-geometry-api-openapi.yml
  format: yaml
  label: ThrustLab Geometry API
  slug: thrustlab-com-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-geometry-api-openapi.yml
- filename: thrustlab-com-geometry-styles-api-openapi.yml
  format: yaml
  label: ThrustLab Geometry Styles API
  slug: thrustlab-com-geometry-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-geometry-styles-api-openapi.yml
- filename: thrustlab-com-health-api-openapi.yml
  format: yaml
  label: ThrustLab Health API
  slug: thrustlab-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-health-api-openapi.yml
- filename: thrustlab-com-projects-api-openapi.yml
  format: yaml
  label: ThrustLab Projects API
  slug: thrustlab-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-projects-api-openapi.yml
- filename: thrustlab-com-public-api-openapi.yml
  format: yaml
  label: ThrustLab Public API
  slug: thrustlab-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-public-api-openapi.yml
- filename: thrustlab-com-simulations-api-openapi.yml
  format: yaml
  label: ThrustLab Simulations API
  slug: thrustlab-com-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-simulations-api-openapi.yml
- filename: thrustlab-com-starred-components-api-openapi.yml
  format: yaml
  label: ThrustLab Starred Components API
  slug: thrustlab-com-starred-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-starred-components-api-openapi.yml
- filename: thrustlab-com-submissions-api-openapi.yml
  format: yaml
  label: ThrustLab Submissions API
  slug: thrustlab-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-submissions-api-openapi.yml
- filename: thrustlab-com-sweeps-api-openapi.yml
  format: yaml
  label: ThrustLab Sweeps API
  slug: thrustlab-com-sweeps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-sweeps-api-openapi.yml
- filename: thrustlab-com-users-api-openapi.yml
  format: yaml
  label: ThrustLab Users API
  slug: thrustlab-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-users-api-openapi.yml
- filename: thrustlab-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: ThrustLab Webhook Endpoints API
  slug: thrustlab-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrustlab-com/openapi/thrustlab-com-webhook-endpoints-api-openapi.yml
auth_types: []
description: Authentication schemes for ThrustLab API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ThrustLab Authentication
name_suffix: Authentication
oauth_flows: []
overview: ThrustLab declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ThrustLab
provider_slug: thrustlab-com
scheme_count: 2
schemes:
- evidence: ThrustLab's /v1/ API uses bearer-token authentication with two interchangeable credentials.
  header: Authorization
  how_to_obtain: Create from the dashboard's API Keys page — the raw key value is shown exactly once.
  location: header
  name: API Key
  type: http-bearer
- evidence: 'The ThrustLab web app ( /dashboard/* ) authenticates against /v1/ using the same Authorization: Bearer header but with Django-issued JWTs.'
  header: Authorization
  how_to_obtain: Log in to the ThrustLab web app, which issues a Django JWT for the session.
  location: header
  name: Web session JWT
  type: http-bearer
slug: thrustlab-com-authentication
source_filename: thrustlab-com-authentication.yml
source_heading: Authentication Profile
source_url: https://thrustlab.com/docs/guides/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thrustlab.com/docs/guides/authentication\nsources:\n- https://thrustlab.com/docs/guides/authentication\n- https://thrustlab.com/docs/quickstart\ndescription: Authentication schemes for ThrustLab API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: ThrustLab's /v1/ API uses bearer-token authentication with two interchangeable credentials.\n  location: header\n  header: Authorization\n  how_to_obtain: Create from the dashboard's API Keys page — the raw key value is shown exactly once.\n- type: http-bearer\n  name: Web session JWT\n  evidence: 'The ThrustLab web app ( /dashboard/* ) authenticates against /v1/ using the same Authorization: Bearer header but with Django-issued\n    JWTs.'\n  location: header\n  header: Authorization\n  how_to_obtain: Log in to the ThrustLab web app, which issues a Django JWT for the session.\nnote: 'Both API keys and JWTs are sent\
  \ using the Authorization: Bearer <value> header.'\ndocs: https://thrustlab.com/docs/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/thrustlab-com/authentication/thrustlab-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- UAV
- Simulation
- Aerospace
- Powertrain
---
