---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dreamscale-labs-checkpoints-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Checkpoints API
  slug: dreamscale-labs-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-checkpoints-api-openapi.yml
- filename: dreamscale-labs-data-sharing-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Data Sharing API
  slug: dreamscale-labs-data-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-data-sharing-api-openapi.yml
- filename: dreamscale-labs-datasets-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Datasets API
  slug: dreamscale-labs-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-datasets-api-openapi.yml
- filename: dreamscale-labs-deployments-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Deployments API
  slug: dreamscale-labs-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-deployments-api-openapi.yml
- filename: dreamscale-labs-endpoints-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Endpoints API
  slug: dreamscale-labs-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-endpoints-api-openapi.yml
- filename: dreamscale-labs-health-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Health API
  slug: dreamscale-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-health-api-openapi.yml
- filename: dreamscale-labs-healthz-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Healthz API
  slug: dreamscale-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-healthz-api-openapi.yml
- filename: dreamscale-labs-integrations-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Integrations API
  slug: dreamscale-labs-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-integrations-api-openapi.yml
- filename: dreamscale-labs-internal-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Internal API
  slug: dreamscale-labs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-internal-api-openapi.yml
- filename: dreamscale-labs-libero-inference-api-openapi.yml
  format: yaml
  label: Dreamscale Labs LIBERO inference API
  slug: dreamscale-labs-libero-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-libero-inference-api-openapi.yml
- filename: dreamscale-labs-models-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Models API
  slug: dreamscale-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-models-api-openapi.yml
- filename: dreamscale-labs-pools-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Pools API
  slug: dreamscale-labs-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-pools-api-openapi.yml
- filename: dreamscale-labs-regions-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Regions API
  slug: dreamscale-labs-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-regions-api-openapi.yml
- filename: dreamscale-labs-sessions-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sessions API
  slug: dreamscale-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sessions-api-openapi.yml
- filename: dreamscale-labs-sim-runs-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sim Runs API
  slug: dreamscale-labs-sim-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sim-runs-api-openapi.yml
- filename: dreamscale-labs-sim-units-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sim Units API
  slug: dreamscale-labs-sim-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sim-units-api-openapi.yml
- filename: dreamscale-labs-status-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Status API
  slug: dreamscale-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-status-api-openapi.yml
- filename: dreamscale-labs-trainings-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Trainings API
  slug: dreamscale-labs-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-trainings-api-openapi.yml
- filename: dreamscale-labs-uploads-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Uploads API
  slug: dreamscale-labs-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-uploads-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dreamscale Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dreamscale Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dreamscale Labs
provider_slug: dreamscale-labs
scheme_count: 2
schemes:
- description: API keys are created in the dashboard (Settings -> API keys, https://app.dreamscalelabs.com/dashboard/settings#api-keys) and supplied via the `DREAMSCALE_API_KEY` environment variable, `dreamscale login --api-key`, or the SDK's `api_key` argument. The docs do not state the HTTP header or wire format.
  name: DREAMSCALE_API_KEY
  revocation: Revoked in Settings -> API keys.
  type: apiKey
- description: '`dreamscale login` opens a browser to sign in and saves a per-machine login key to ~/.dreamscale/config.toml. "Each machine holds one login key: logging in again revokes the key the last login saved." `dreamscale auth logout` revokes it.'
  type: login-key
slug: dreamscale-labs-authentication
source_filename: dreamscale-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource:\n- https://docs.dreamscalelabs.com/reference/cli.md\n- https://docs.dreamscalelabs.com/reference/sdk.md\ndocs: https://docs.dreamscalelabs.com/reference/cli#dreamscale-login\nname: Dreamscale Labs authentication\nschemes:\n- type: apiKey\n  name: DREAMSCALE_API_KEY\n  description: API keys are created in the dashboard (Settings -> API keys, https://app.dreamscalelabs.com/dashboard/settings#api-keys) and supplied via the `DREAMSCALE_API_KEY` environment variable, `dreamscale login --api-key`, or the SDK's `api_key` argument. The docs do not state the HTTP header or wire format.\n  revocation: Revoked in Settings -> API keys.\n- type: login-key\n  description: '`dreamscale login` opens a browser to sign in and saves a per-machine login key to ~/.dreamscale/config.toml. \"Each machine holds one login key: logging in again revokes the key the last login saved.\" `dreamscale auth logout` revokes it.'\nprecedence: DREAMSCALE_API_KEY,\
  \ then the saved `dreamscale login` key.\ncontract_note: The control-plane OpenAPI (openapi/dreamscale-labs-openapi.yml) declares no securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/dreamscale-labs/authentication/dreamscale-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Robotics
- Physical AI
- Machine Learning
- Model Training
- Inference
- GPU Cloud
- Foundation Models
---
