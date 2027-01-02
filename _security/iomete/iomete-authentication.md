---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iomete-openapi-generated.yml
  format: yaml
  label: IOMETE API
  slug: iomete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iomete/openapi/_ae-authored/iomete-openapi-generated.yml
auth_types: []
description: Authentication schemes for IOMETE API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: IOMETE Authentication
name_suffix: Authentication
oauth_flows: []
overview: IOMETE declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: IOMETE
provider_slug: iomete
scheme_count: 1
schemes:
- evidence: Send the token in the X-API-Token header.
  header: X-API-Token
  how_to_obtain: Create a token via Settings > Access Tokens and click New access token.
  location: header
  name: X-API-Token
  type: apiKey
slug: iomete-authentication
source_filename: iomete-authentication.yml
source_heading: Authentication Profile
source_url: https://iomete.com/resources/user-guide/access-tokens/personal
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://iomete.com/resources/user-guide/access-tokens/personal\nsources:\n- https://iomete.com/resources/user-guide/access-tokens/personal\n- https://iomete.com/resources\n- https://iomete.com/resources/reference/sql-quick-start/sql-ddl-examples\n- https://iomete.com/resources/reference/sql-quick-start/dml-operations\ndescription: Authentication schemes for IOMETE API\nschemes:\n- type: apiKey\n  name: X-API-Token\n  evidence: Send the token in the X-API-Token header.\n  location: header\n  header: X-API-Token\n  how_to_obtain: Create a token via Settings > Access Tokens and click New access token.\ndocs: https://iomete.com/resources/user-guide/access-tokens/personal\n"
source_yaml_url: https://artifacts.apis.io/iomete/authentication/iomete-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Lakehouse
- Sovereign Data
- Artificial Intelligence
- Hybrid Deployment
---
