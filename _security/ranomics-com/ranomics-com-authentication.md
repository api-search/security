---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ranomics-com-experiments-api-openapi.yml
  format: yaml
  label: Ranomics Experiments API
  slug: ranomics-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-experiments-api-openapi.yml
- filename: ranomics-com-quotes-api-openapi.yml
  format: yaml
  label: Ranomics Quotes API
  slug: ranomics-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-quotes-api-openapi.yml
- filename: ranomics-com-targets-api-openapi.yml
  format: yaml
  label: Ranomics Targets API
  slug: ranomics-com-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranomics-com/openapi/ranomics-com-targets-api-openapi.yml
auth_types: []
description: Ranomics API uses a Bearer token for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ranomics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ranomics declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ranomics
provider_slug: ranomics-com
scheme_count: 1
schemes:
- evidence: A Bearer token (rk_live_...) minted at tools.ranomics.com/account/api-keys .
  header: Authorization
  how_to_obtain: Minted at tools.ranomics.com/account/api-keys.
  location: header
  name: Bearer token
  type: http-bearer
slug: ranomics-com-authentication
source_filename: ranomics-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.ranomics.com/platform/quickstart
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.ranomics.com/platform/quickstart\nsources:\n- https://www.ranomics.com/platform/quickstart\ndescription: Ranomics API uses a Bearer token for authentication.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: A Bearer token (rk_live_...) minted at tools.ranomics.com/account/api-keys .\n  location: header\n  header: Authorization\n  how_to_obtain: Minted at tools.ranomics.com/account/api-keys.\ndocs: https://www.ranomics.com/platform/quickstart\n"
source_yaml_url: https://artifacts.apis.io/ranomics-com/authentication/ranomics-com-authentication.yml
summary_line: 1 scheme
tags:
- Biotechnology
- CRO
- Protein Engineering
- Cell Engineering
- Artificial Intelligence
---
