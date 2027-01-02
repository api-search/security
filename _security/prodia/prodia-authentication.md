---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prodia-embedding-information-api-openapi.yml
  format: yaml
  label: Prodia Embedding Information API
  slug: prodia-embedding-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-embedding-information-api-openapi.yml
- filename: prodia-image-upscaling-api-openapi.yml
  format: yaml
  label: Prodia Image Upscaling API
  slug: prodia-image-upscaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-image-upscaling-api-openapi.yml
- filename: prodia-job-information-api-openapi.yml
  format: yaml
  label: Prodia Job Information API
  slug: prodia-job-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-job-information-api-openapi.yml
- filename: prodia-lora-information-api-openapi.yml
  format: yaml
  label: Prodia Lora Information API
  slug: prodia-lora-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-lora-information-api-openapi.yml
- filename: prodia-model-checkpoint-information-api-openapi.yml
  format: yaml
  label: Prodia Model/Checkpoint Information API
  slug: prodia-model-checkpoint-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-model-checkpoint-information-api-openapi.yml
- filename: prodia-sampler-information-api-openapi.yml
  format: yaml
  label: Prodia Sampler Information API
  slug: prodia-sampler-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sampler-information-api-openapi.yml
- filename: prodia-sd-1-x-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SD 1.X Image Generation API
  slug: prodia-sd-1-x-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sd-1-x-image-generation-api-openapi.yml
- filename: prodia-sdxl-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SDXL Image Generation API
  slug: prodia-sdxl-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sdxl-image-generation-api-openapi.yml
- filename: prodia-utilities-api-openapi.yml
  format: yaml
  label: Prodia Utilities API
  slug: prodia-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-utilities-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Prodia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prodia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Prodia
provider_slug: prodia
scheme_count: 1
schemes:
- evidence: 'curl --fail-with-body --silent --show-error \  -H "Authorization: Bearer $PRODIA_TOKEN" \'
  header: Authorization
  how_to_obtain: Create a token in the API Dashboard (https://app.prodia.com/api).
  location: header
  name: Bearer Token
  type: http-bearer
slug: prodia-authentication
source_filename: prodia-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.prodia.com/llms/job-types/inference-partner-kling-token-v1.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.prodia.com/llms/job-types/inference-partner-kling-token-v1.md\nsources:\n- https://docs.prodia.com/llms/job-types/inference-partner-kling-token-v1.md\n- https://docs.prodia.com/llms/index.md\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'curl --fail-with-body --silent --show-error \\  -H \"Authorization: Bearer $PRODIA_TOKEN\" \\'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in the API Dashboard (https://app.prodia.com/api).\ndocs: https://docs.prodia.com/llms/job-types/inference-partner-kling-token-v1.md\n"
source_yaml_url: https://artifacts.apis.io/prodia/authentication/prodia-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Platform
---
