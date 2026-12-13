---
anonymous_access: false
api_key_in: []
api_specs:
- filename: workmagic-io-enrich-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Enrich Orders API
  slug: workmagic-io-enrich-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-enrich-orders-api-openapi.yml
- filename: workmagic-io-extras-api-openapi.yml
  format: yaml
  label: WorkMagic Extras API
  slug: workmagic-io-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-extras-api-openapi.yml
- filename: workmagic-io-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Orders API
  slug: workmagic-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-orders-api-openapi.yml
auth_types: []
description: WorkMagic uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WorkMagic Authentication
name_suffix: Authentication
oauth_flows: []
overview: WorkMagic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WorkMagic
provider_slug: workmagic-io
scheme_count: 1
schemes:
- evidence: 'Account Authentication: Use the Header X-API-KEY as the unified authentication method.'
  header: X-API-KEY
  how_to_obtain: The API Key is generated in WorkMagic Settings (Data Integration > Sales Data) or during onboarding step 2 > Store data > Order API Integration.
  location: header
  name: X-API-KEY
  type: apiKey
slug: workmagic-io-authentication
source_filename: workmagic-io-authentication.yml
source_heading: Authentication Profile
source_url: https://help.workmagic.io/en/articles/9438050-onboarding-101
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.workmagic.io/en/articles/9438050-onboarding-101\nsources:\n- https://help.workmagic.io/en/articles/9438050-onboarding-101\n- https://help.workmagic.io/en/articles/10722509-workmagic-custom-site-technical-onboarding\n- https://help.workmagic.io/en/articles/11113757-how-to-setup-lift-test-on-meta-ads-automatic-manual-setup\n- https://help.workmagic.io/en/articles/11113762-how-to-setup-lift-test-on-tiktok-ads-automatic-manual-setup\ndescription: WorkMagic uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: X-API-KEY\n  evidence: 'Account Authentication: Use the Header X-API-KEY as the unified authentication method.'\n  location: header\n  header: X-API-KEY\n  how_to_obtain: The API Key is generated in WorkMagic Settings (Data Integration > Sales Data) or during onboarding step 2 > Store data > Order\n    API Integration.\nnote: No other authentication\
  \ methods (OAuth, http-bearer, etc.) are mentioned on the provided pages.\ndocs: https://help.workmagic.io/en/articles/9438050-onboarding-101\n"
source_yaml_url: https://artifacts.apis.io/workmagic-io/authentication/workmagic-io-authentication.yml
summary_line: 1 scheme
tags:
- Incrementality
- Attribution
- Media Mix Modeling
- Marketing Analytics
---
