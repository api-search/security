---
anonymous_access: false
api_key_in: []
api_specs:
- filename: corsa-openapi-generated.yml
  format: yaml
  label: Corsa API
  slug: corsa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsa/openapi/_ae-authored/corsa-openapi-generated.yml
auth_types: []
description: Authentication schemes for Corsa API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Corsa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Corsa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Corsa
provider_slug: corsa
scheme_count: 1
schemes:
- evidence: All API requests are authenticated using a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: API keys are created in the Developers Hub within the Corsa dashboard.
  location: header
  name: Bearer
  type: http-bearer
slug: corsa-authentication
source_filename: corsa-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.corsa.finance/api/authentication
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.corsa.finance/api/authentication\nsources:\n- https://docs.corsa.finance/api/authentication\n- https://docs.corsa.finance/developer-quickstart\ndescription: Authentication schemes for Corsa API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All API requests are authenticated using a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are created in the Developers Hub within the Corsa dashboard.\ndocs: https://docs.corsa.finance/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/corsa/authentication/corsa-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Compliance
- AML
- Risk Management
---
