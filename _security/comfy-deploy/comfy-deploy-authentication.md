---
anonymous_access: false
api_key_in: []
api_specs:
- filename: comfy-deploy-callbacks-api-openapi.yml
  format: yaml
  label: Comfy Deploy Callbacks API
  slug: comfy-deploy-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-callbacks-api-openapi.yml
- filename: comfy-deploy-run-api-openapi.yml
  format: yaml
  label: Comfy Deploy Run API
  slug: comfy-deploy-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comfy-deploy/openapi/comfy-deploy-run-api-openapi.yml
auth_types: []
description: Authentication for Comfy Deploy machines
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Comfy Deploy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Comfy Deploy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Comfy Deploy
provider_slug: comfy-deploy
scheme_count: 1
schemes:
- evidence: 'Classic Machines : ComfyDeploy sends Basic auth requests to your ngrok-protected endpoint'
  header: Authorization
  location: header
  name: Basic
  type: http-basic
slug: comfy-deploy-authentication
source_filename: comfy-deploy-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.comfydeploy.com/docs/machines/on-premise-setup
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.comfydeploy.com/docs/machines/on-premise-setup\nsources:\n- https://docs.comfydeploy.com/docs/machines/on-premise-setup\ndescription: Authentication for Comfy Deploy machines\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: 'Classic Machines : ComfyDeploy sends Basic auth requests to your ngrok-protected endpoint'\n  location: header\n  header: Authorization\ndocs: https://docs.comfydeploy.com/docs/machines/on-premise-setup\n"
source_yaml_url: https://artifacts.apis.io/comfy-deploy/authentication/comfy-deploy-authentication.yml
summary_line: 1 scheme
tags:
- Cloud GPU
- ComfyUI
- Team Collaboration
- Generative AI
---
