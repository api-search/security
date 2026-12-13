---
anonymous_access: false
api_key_in: []
api_specs:
- filename: facets-cloud-openapi-generated.yml
  format: yaml
  label: Facets.cloud API
  slug: facets-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facets-cloud/openapi/_ae-authored/facets-cloud-openapi-generated.yml
auth_types: []
description: Authentication methods for Praxis and Facets APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Facets.cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Facets.cloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Facets.cloud
provider_slug: facets-cloud
scheme_count: 1
schemes:
- evidence: 'Send the key as a bearer token on every request: Authorization: Bearer <your-key>'
  header: Authorization
  how_to_obtain: Create an API key under Settings > API Keys in the Facets UI; copy the key when it is shown.
  location: header
  name: Praxis API Key
  type: http-bearer
slug: facets-cloud-authentication
source_filename: facets-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://www.facets.cloud/docs/praxis/api-keys
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.facets.cloud/docs/praxis/api-keys\nsources:\n- https://www.facets.cloud/docs/praxis/api-keys\n- https://www.facets.cloud/docs/praxis/integrations\n- https://www.facets.cloud/docs/features-and-guides/cli/installation\n- https://www.facets.cloud/docs/getting-started/get-your-control-plane-saas\ndescription: Authentication methods for Praxis and Facets APIs\nschemes:\n- type: http-bearer\n  name: Praxis API Key\n  evidence: 'Send the key as a bearer token on every request: Authorization: Bearer <your-key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings > API Keys in the Facets UI; copy the key when it is shown.\ndocs: https://www.facets.cloud/docs/praxis/api-keys\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/facets-cloud/authentication/facets-cloud-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Platform Engineering
- DevOps
- Automation
---
