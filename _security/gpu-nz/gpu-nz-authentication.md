---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gpu-nz-account-api-openapi.yml
  format: yaml
  label: gpu.nz Account API
  slug: gpu-nz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-account-api-openapi.yml
- filename: gpu-nz-auth-api-openapi.yml
  format: yaml
  label: gpu.nz Auth API
  slug: gpu-nz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-auth-api-openapi.yml
- filename: gpu-nz-catalog-api-openapi.yml
  format: yaml
  label: gpu.nz Catalog API
  slug: gpu-nz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-catalog-api-openapi.yml
- filename: gpu-nz-instances-api-openapi.yml
  format: yaml
  label: gpu.nz Instances API
  slug: gpu-nz-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-instances-api-openapi.yml
- filename: gpu-nz-keys-api-openapi.yml
  format: yaml
  label: gpu.nz Keys API
  slug: gpu-nz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-keys-api-openapi.yml
- filename: gpu-nz-ssh-api-openapi.yml
  format: yaml
  label: gpu.nz Ssh API
  slug: gpu-nz-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-ssh-api-openapi.yml
auth_types: []
description: Authentication for gpu.nz API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: gpu.nz Authentication
name_suffix: Authentication
oauth_flows: []
overview: gpu.nz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: gpu.nz
provider_slug: gpu-nz
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer $GPUNZ_API_KEY'
  header: Authorization
  how_to_obtain: 'Create one in the console: Keys → API keys. Or run gpunz login and the key is issued for you.'
  location: header
  name: Bearer
  type: http-bearer
slug: gpu-nz-authentication
source_filename: gpu-nz-authentication.yml
source_heading: Authentication Profile
source_url: https://gpu.nz/en/code/signing
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://gpu.nz/en/code/signing\nsources:\n- https://gpu.nz/en/code/signing\n- https://gpu.nz/en/podbor\n- https://gpu.nz/en/docs\ndescription: Authentication for gpu.nz API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer $GPUNZ_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create one in the console: Keys → API keys. Or run gpunz login and the key is issued for you.'\ndocs: https://gpu.nz/en/code/signing\n"
source_yaml_url: https://artifacts.apis.io/gpu-nz/authentication/gpu-nz-authentication.yml
summary_line: 1 scheme
tags:
- Cloud
- GPU
- Rentals
- Artificial Intelligence
- Compute
---
