---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lululab-billing-api-openapi.yml
  format: yaml
  label: Lululab Billing API
  slug: lululab-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-billing-api-openapi.yml
- filename: lululab-creative-tasks-api-openapi.yml
  format: yaml
  label: Lululab Creative tasks API
  slug: lululab-creative-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-creative-tasks-api-openapi.yml
- filename: lululab-files-and-assets-api-openapi.yml
  format: yaml
  label: Lululab Files and assets API
  slug: lululab-files-and-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-files-and-assets-api-openapi.yml
- filename: lululab-getting-started-api-openapi.yml
  format: yaml
  label: Lululab Getting started API
  slug: lululab-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-getting-started-api-openapi.yml
- filename: lululab-language-models-api-openapi.yml
  format: yaml
  label: Lululab Language models API
  slug: lululab-language-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-language-models-api-openapi.yml
- filename: lululab-models-and-references-api-openapi.yml
  format: yaml
  label: Lululab Models and references API
  slug: lululab-models-and-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-models-and-references-api-openapi.yml
auth_types: []
description: LuluLab uses a simple API key authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lululab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lululab declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lululab
provider_slug: lululab
scheme_count: 1
schemes:
- evidence: Send the raw luk- API key. Do not add Bearer.
  header: Authorization
  how_to_obtain: Get an API key from the My Keys page in the LuluLab console.
  location: header
  name: ApiKey
  type: apiKey
slug: lululab-authentication
source_filename: lululab-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lululab.ai/quickstart.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lululab.ai/quickstart.md\nsources:\n- https://docs.lululab.ai/quickstart.md\n- https://docs.lululab.ai/endpoints/getting-started/create-a-temporary-upload-destination.md\n- https://docs.lululab.ai/endpoints/getting-started/list-uploaded-files.md\n- https://docs.lululab.ai/endpoints/getting-started/estimate-credits.md\ndescription: LuluLab uses a simple API key authentication scheme.\nschemes:\n- type: apiKey\n  name: ApiKey\n  evidence: Send the raw luk- API key. Do not add Bearer.\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key from the My Keys page in the LuluLab console.\ndocs: https://docs.lululab.ai/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/lululab/authentication/lululab-authentication.yml
summary_line: 1 scheme
tags:
- AI Video
- Ad Remix
- E-Commerce
- DTC Brands
- TikTok Ads
---
