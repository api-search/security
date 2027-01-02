---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reliantlabs-io-reliant-engine-v1-engineapprovalservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Approval Service API
  slug: reliantlabs-io-reliant-engine-v1-engineapprovalservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineapprovalservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineenduserservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine End User Service API
  slug: reliantlabs-io-reliant-engine-v1-engineenduserservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineenduserservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-enginerunservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Run Service API
  slug: reliantlabs-io-reliant-engine-v1-enginerunservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-enginerunservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineusageservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Usage Service API
  slug: reliantlabs-io-reliant-engine-v1-engineusageservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineusageservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Webhook Endpoint Service API
  slug: reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-enginewebhookendpointservice-api-openapi.yml
- filename: reliantlabs-io-reliant-engine-v1-engineworkflowservice-api-openapi.yml
  format: yaml
  label: Reliant Forge Reliant.engine.v1.Engine Workflow Service API
  slug: reliantlabs-io-reliant-engine-v1-engineworkflowservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliantlabs-io/openapi/reliantlabs-io-reliant-engine-v1-engineworkflowservice-api-openapi.yml
auth_types: []
description: Authentication for Reliant services is performed via an OAuth2 flow used by the CLI login command.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Reliant Forge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reliant Forge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Reliant Forge
provider_slug: reliantlabs-io
scheme_count: 1
schemes:
- authorize_url: https://admin.reliantapi.com/oauth/authorize?client_id=reliant-cli&…&redirect_uri=http%3A%2F%2F127.0.0.1%3A35167%2Fcallback&…&scope=reliant%3Aapi+deploy%3Aread+deploy%3Awrite+secret%3Aread+secret%3Awrite+domain%3Aread+domain%3Awrite&…
  evidence: "Opening your browser to log in.\nIf it does not open, visit:\n    https://admin.reliantapi.com/oauth/authorize?client_id=reliant-cli&…&redirect_uri=http%3A%2F%2F127.0.0.1%3A35167%2Fcallback&…&scope=reliant%3Aapi+deploy%3Aread+deploy%3Awrite+secret%3Aread+secret%3Awrite+domain%3Aread+domain%3Awrite&…"
  how_to_obtain: Run `reliant auth login` (or `reliant auth login --device` for headless machines) to start the OAuth flow and receive an access token.
  name: CLI login
  type: oauth2
slug: reliantlabs-io-authentication
source_filename: reliantlabs-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.reliantlabs.io/settings/api-keys.md
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.reliantlabs.io/settings/api-keys.md\nsources:\n- https://docs.reliantlabs.io/settings/api-keys.md\n- https://docs.reliantlabs.io/guides/forge/call-llm-from-deployed-app.md\n- https://docs.reliantlabs.io/getting-started/deploy-your-app.md\n- https://docs.reliantlabs.io/cli/sign-in.md\ndescription: Authentication for Reliant services is performed via an OAuth2 flow used by the CLI login command.\nschemes:\n- type: oauth2\n  name: CLI login\n  evidence: \"Opening your browser to log in.\\nIf it does not open, visit:\\n    https://admin.reliantapi.com/oauth/authorize?client_id=reliant-cli&…&redirect_uri=http%3A%2F%2F127.0.0.1%3A35167%2Fcallback&…&scope=reliant%3Aapi+deploy%3Aread+deploy%3Awrite+secret%3Aread+secret%3Awrite+domain%3Aread+domain%3Awrite&…\"\n  authorize_url: https://admin.reliantapi.com/oauth/authorize?client_id=reliant-cli&…&redirect_uri=http%3A%2F%2F127.0.0.1%3A35167%2Fcallback&…&scope=reliant%3Aapi+deploy%3Aread+deploy%3Awrite+secret%3Aread+secret%3Awrite+domain%3Aread+domain%3Awrite&…\n\
  \  how_to_obtain: Run `reliant auth login` (or `reliant auth login --device` for headless machines) to start the OAuth flow and receive an access\n    token.\ndocs: https://docs.reliantlabs.io/settings/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/reliantlabs-io/authentication/reliantlabs-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cloud
- Platform
- Deployment
- Monitoring
---
