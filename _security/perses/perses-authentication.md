---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perses-dashboards-api-openapi.yml
  format: yaml
  label: Perses Dashboards API
  slug: perses-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-dashboards-api-openapi.yml
- filename: perses-global-datasources-api-openapi.yml
  format: yaml
  label: Perses Global Datasources API
  slug: perses-global-datasources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-global-datasources-api-openapi.yml
- filename: perses-projects-api-openapi.yml
  format: yaml
  label: Perses Projects API
  slug: perses-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-projects-api-openapi.yml
- filename: perses-data-sources-api-openapi.yml
  format: yaml
  label: Perses Data Sources API
  slug: perses-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-data-sources-api-openapi.yml
auth_types: []
description: Authentication methods published for Perses
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Perses Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perses declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Perses
provider_slug: perses
scheme_count: 2
schemes:
- evidence: Login is done through http POST on /api/auth/providers/native/login.
  header: Authorization
  how_to_obtain: POST JSON with login and password to <PERSES_URL>/api/auth/providers/native/login, then use the returned access_token as a Bearer token in the Authorization header.
  location: header
  name: Native provider
  type: http-bearer
- authorize_url: https://github.com/login/oauth/authorize
  evidence: It is possible to configure Perses to sign in user with an external identity provider supporting OIDC/Oauth.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: User initiates login via Perses UI, which redirects to the provider's authorize URL; after consent Perses receives a code at /api/auth/providers/{oidc|oauth}/{slug_id}/callback and exchanges it for tokens.
  location: header
  name: External OIDC/OAuth provider
  scopes:
  - openid
  - profile
  - email
  - User.read
  - roles
  type: oauth2
slug: perses-authentication
source_filename: perses-authentication.yml
source_heading: Authentication Profile
source_url: https://perses.dev/docs/perses/latest/concepts/authentication/
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://perses.dev/docs/perses/latest/concepts/authentication/\nsources:\n- https://perses.dev/docs/perses/latest/concepts/authentication/\n- https://perses.dev/docs/perses/latest/configuration/oauth-configuration-helpers/\n- https://perses.dev/docs/helm-charts/auth-secrets/\n- https://perses.dev/docs/perses/latest/getting-started/\ndescription: Authentication methods published for Perses\nschemes:\n- type: http-bearer\n  name: Native provider\n  evidence: Login is done through http POST on /api/auth/providers/native/login.\n  location: header\n  header: Authorization\n  how_to_obtain: POST JSON with login and password to <PERSES_URL>/api/auth/providers/native/login, then use the returned access_token as a Bearer\n    token in the Authorization header.\n- type: oauth2\n  name: External OIDC/OAuth provider\n  evidence: It is possible to configure Perses to sign in user with an external\
  \ identity provider supporting OIDC/Oauth.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://github.com/login/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - User.read\n  - roles\n  how_to_obtain: User initiates login via Perses UI, which redirects to the provider's authorize URL; after consent Perses receives a code at\n    /api/auth/providers/{oidc|oauth}/{slug_id}/callback and exchanges it for tokens.\ndocs: https://perses.dev/docs/perses/latest/concepts/authentication/\n"
source_yaml_url: https://artifacts.apis.io/perses/authentication/perses-authentication.yml
summary_line: 2 schemes
tags:
- CNCF
- Dashboards
- Monitoring
- Observability
- Open Source
- Time Series
- Visualization
---
