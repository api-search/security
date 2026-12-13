---
anonymous_access: false
api_key_in: []
api_specs:
- filename: disclosedlabs-com-coas-api-openapi.yml
  format: yaml
  label: Disclosed Labs COAs API
  slug: disclosedlabs-com-coas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-coas-api-openapi.yml
- filename: disclosedlabs-com-labs-api-openapi.yml
  format: yaml
  label: Disclosed Labs Labs API
  slug: disclosedlabs-com-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-labs-api-openapi.yml
- filename: disclosedlabs-com-meta-api-openapi.yml
  format: yaml
  label: Disclosed Labs Meta API
  slug: disclosedlabs-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-meta-api-openapi.yml
- filename: disclosedlabs-com-peptides-api-openapi.yml
  format: yaml
  label: Disclosed Labs Peptides API
  slug: disclosedlabs-com-peptides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-peptides-api-openapi.yml
- filename: disclosedlabs-com-prices-api-openapi.yml
  format: yaml
  label: Disclosed Labs Prices API
  slug: disclosedlabs-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-prices-api-openapi.yml
- filename: disclosedlabs-com-vendors-api-openapi.yml
  format: yaml
  label: Disclosed Labs Vendors API
  slug: disclosedlabs-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disclosedlabs-com/openapi/disclosedlabs-com-vendors-api-openapi.yml
auth_types: []
description: Authentication schemes for Disclosed Labs API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Disclosed Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Disclosed Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Disclosed Labs
provider_slug: disclosedlabs-com
scheme_count: 1
schemes:
- evidence: Add it as a Bearer token.
  header: Authorization
  how_to_obtain: Create a free account (email + password), name the key, and copy the key shown only once.
  location: header
  name: Bearer
  type: http-bearer
slug: disclosedlabs-com-authentication
source_filename: disclosedlabs-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.disclosedlabs.com/developers/getting-started
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.disclosedlabs.com/developers/getting-started\nsources:\n- https://www.disclosedlabs.com/developers/getting-started\ndescription: Authentication schemes for Disclosed Labs API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Add it as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a free account (email + password), name the key, and copy the key shown only once.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes are documented on the page.\ndocs: https://www.disclosedlabs.com/developers/getting-started\n"
source_yaml_url: https://artifacts.apis.io/disclosedlabs-com/authentication/disclosedlabs-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Healthcare
- FDA
- Peptides
---
