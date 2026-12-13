---
anonymous_access: false
api_key_in: []
api_specs:
- filename: senlay-cloud-agents-api-openapi.yml
  format: yaml
  label: Senlay Agents API
  slug: senlay-cloud-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-agents-api-openapi.yml
- filename: senlay-cloud-layer-stack-api-openapi.yml
  format: yaml
  label: Senlay Layer Stack API
  slug: senlay-cloud-layer-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-layer-stack-api-openapi.yml
- filename: senlay-cloud-physical-world-model-api-openapi.yml
  format: yaml
  label: Senlay Physical World Model API
  slug: senlay-cloud-physical-world-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-physical-world-model-api-openapi.yml
- filename: senlay-cloud-public-api-openapi.yml
  format: yaml
  label: Senlay Public API
  slug: senlay-cloud-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-public-api-openapi.yml
- filename: senlay-cloud-risk-events-api-openapi.yml
  format: yaml
  label: Senlay Risk Events API
  slug: senlay-cloud-risk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-risk-events-api-openapi.yml
- filename: senlay-cloud-trial-api-openapi.yml
  format: yaml
  label: Senlay Trial API
  slug: senlay-cloud-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-trial-api-openapi.yml
auth_types: []
description: Clients authenticate by providing the API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Senlay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Senlay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Senlay
provider_slug: senlay-cloud
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer YOUR_KEY" "https://senlay.cloud/api/v1/sense?lat=36.01&lng=-5.60&field=drone"'
  header: Authorization
  how_to_obtain: Create an account on the Senlay registration page, then a key is displayed once; copy and store it.
  location: header
  name: API Key
  type: http-bearer
slug: senlay-cloud-authentication
source_filename: senlay-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://senlay.cloud/register.html
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://senlay.cloud/register.html\nsources:\n- https://senlay.cloud/register.html\ndescription: Clients authenticate by providing the API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'curl -H \"Authorization: Bearer YOUR_KEY\" \"https://senlay.cloud/api/v1/sense?lat=36.01&lng=-5.60&field=drone\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an account on the Senlay registration page, then a key is displayed once; copy and store it.\nnote: No OAuth2, apiKey, or other authentication flows are described on the page.\ndocs: https://senlay.cloud/register.html\n"
source_yaml_url: https://artifacts.apis.io/senlay-cloud/authentication/senlay-cloud-authentication.yml
summary_line: 1 scheme
tags:
- Physical-World
- Artificial Intelligence
- Robotics
- Sensors
- Data Intelligence
---
