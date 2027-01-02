---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trainy-auth-api-openapi.yml
  format: yaml
  label: Trainy Auth API
  slug: trainy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-auth-api-openapi.yml
- filename: trainy-dashboards-api-openapi.yml
  format: yaml
  label: Trainy Dashboards API
  slug: trainy-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-dashboards-api-openapi.yml
- filename: trainy-projects-api-openapi.yml
  format: yaml
  label: Trainy Projects API
  slug: trainy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-projects-api-openapi.yml
- filename: trainy-runs-api-openapi.yml
  format: yaml
  label: Trainy Runs API
  slug: trainy-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-runs-api-openapi.yml
auth_types: []
description: Authentication methods for Trainy APIs and cluster access.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Trainy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trainy declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Trainy
provider_slug: trainy
scheme_count: 3
schemes:
- applies_to: Pluto REST API (https://pluto-api.trainy.ai)
  evidence: 'description: API key obtained from the mlop dashboard'
  header: Authorization
  how_to_obtain: Create an API key in the Pluto dashboard under Settings > Developers > API Keys (keys are prefixed mlps_).
  location: header
  name: bearerAuth
  type: http-bearer
- applies_to: Pluto MCP server (https://pluto-mcp.trainy.ai/mcp/)
  authorization_endpoint: https://pluto-mcp.trainy.ai/authorize
  evidence: https://pluto-mcp.trainy.ai/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: pluto-mcp-oauth
  note: Docs also show the MCP server accepting a Pluto API key as Authorization Bearer.
  pkce: S256
  registration_endpoint: https://pluto-mcp.trainy.ai/register
  scopes:
  - mcp:tools
  token_endpoint: https://pluto-mcp.trainy.ai/token
  type: oauth2
- applies_to: Konduktor managed Kubernetes clusters
  evidence: https://docs.trainy.ai/authentication.md
  methods:
  - Teleport with identity providers (e.g. Google)
  - Tailscale
  name: konduktor-cluster
  type: cluster-access
slug: trainy-authentication
source_filename: trainy-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trainy.ai/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trainy.ai/authentication.md\nsources:\n- https://docs.trainy.ai/authentication.md\n- https://docs.trainy.ai/api-reference/auth/validate-api-key.md\n- https://docs.trainy.ai/setup.md\n- https://docs.trainy.ai/quickstart.md\n- https://docs.trainy.ai/pluto/mcp.md\ndescription: Authentication methods for Trainy APIs and cluster access.\nschemes:\n- type: http-bearer\n  name: bearerAuth\n  evidence: 'description: API key obtained from the mlop dashboard'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Pluto dashboard under Settings > Developers > API Keys (keys are prefixed mlps_).\n  applies_to: Pluto REST API (https://pluto-api.trainy.ai)\n- type: oauth2\n  name: pluto-mcp-oauth\n  applies_to: Pluto MCP server (https://pluto-mcp.trainy.ai/mcp/)\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint:\
  \ https://pluto-mcp.trainy.ai/authorize\n  token_endpoint: https://pluto-mcp.trainy.ai/token\n  registration_endpoint: https://pluto-mcp.trainy.ai/register\n  scopes:\n  - mcp:tools\n  evidence: https://pluto-mcp.trainy.ai/.well-known/oauth-authorization-server\n  note: Docs also show the MCP server accepting a Pluto API key as Authorization Bearer.\n- type: cluster-access\n  name: konduktor-cluster\n  applies_to: Konduktor managed Kubernetes clusters\n  methods:\n  - Teleport with identity providers (e.g. Google)\n  - Tailscale\n  evidence: https://docs.trainy.ai/authentication.md\ndocs: https://docs.trainy.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/trainy/authentication/trainy-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Machine Learning
- MLOps
- Experiment Tracking
- GPU
- Kubernetes
- AI Infrastructure
- MCP
---
