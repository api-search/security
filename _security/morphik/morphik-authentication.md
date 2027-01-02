---
anonymous_access: false
api_key_in: []
api_specs:
- filename: morphik-openapi-generated.yml
  format: yaml
  label: Morphik API
  slug: morphik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morphik/openapi/_ae-authored/morphik-openapi-generated.yml
auth_types: []
description: Morphik API uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Morphik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Morphik declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Morphik
provider_slug: morphik
scheme_count: 1
schemes:
- evidence: 'curl https://api.morphik.ai/api-keys \ -H "Authorization: Bearer $MORPHIK_API_KEY"'
  header: Authorization
  how_to_obtain: Obtain an API key from the Morphik dashboard and set it as the MORPHIK_API_KEY environment variable.
  location: header
  name: Authorization
  type: apiKey
slug: morphik-authentication
source_filename: morphik-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.morphik.ai/docs/api-reference/ee--connectors/connector-oauth-callback
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.morphik.ai/docs/api-reference/ee--connectors/connector-oauth-callback\nsources:\n- https://dev.morphik.ai/docs/api-reference/ee--connectors/connector-oauth-callback\n- https://dev.morphik.ai:443/docs/api-reference/models/list-api-keys\n- https://dev.morphik.ai:443/docs/api-reference/models/save-api-key\n- https://dev.morphik.ai:443/docs/api-reference/ee--connectors/connector-oauth-callback\ndescription: Morphik API uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'curl https://api.morphik.ai/api-keys \\ -H \"Authorization: Bearer $MORPHIK_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key from the Morphik dashboard and set it as the MORPHIK_API_KEY environment variable.\ndocs: https://dev.morphik.ai/docs/api-reference/ee--connectors/connector-oauth-callback\n"
source_yaml_url: https://artifacts.apis.io/morphik/authentication/morphik-authentication.yml
summary_line: 1 scheme
tags:
- Accounts Payable
- Billing
- Collection
- Payroll
- Artificial Intelligence
- Back Office
- Compliance
---
