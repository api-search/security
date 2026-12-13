---
anonymous_access: false
api_key_in: []
api_specs:
- filename: movekit-com-account-api-openapi.yml
  format: yaml
  label: MoveKit Account API
  slug: movekit-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-account-api-openapi.yml
- filename: movekit-com-deliveries-api-openapi.yml
  format: yaml
  label: MoveKit Deliveries API
  slug: movekit-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-deliveries-api-openapi.yml
- filename: movekit-com-exercises-api-openapi.yml
  format: yaml
  label: MoveKit Exercises API
  slug: movekit-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-exercises-api-openapi.yml
- filename: movekit-com-taxonomies-api-openapi.yml
  format: yaml
  label: MoveKit Taxonomies API
  slug: movekit-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movekit-com/openapi/movekit-com-taxonomies-api-openapi.yml
auth_types: []
description: MoveKit uses an API key passed as a Bearer token in the Authorization header. No other authentication methods are documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MoveKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: MoveKit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MoveKit
provider_slug: movekit-com
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer $MOVEKIT_API_KEY" \"https://api.movekit.com/v1/embeds\"'
  header: Authorization
  how_to_obtain: Create a key on the purchases page (https://movekit.com/account/purchases?from=api#api-keys) and set it in the MOVEKIT_API_KEY environment variable or .env.local file.
  location: header
  name: Bearer
  type: http-bearer
slug: movekit-com-authentication
source_filename: movekit-com-authentication.yml
source_heading: Authentication Profile
source_url: https://movekit.com/docs/quickstart.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://movekit.com/docs/quickstart.md\nsources:\n- https://movekit.com/docs/quickstart.md\n- https://movekit.com/docs/hosted.md\n- https://movekit.com/docs/quickstart\ndescription: MoveKit uses an API key passed as a Bearer token in the Authorization header. No other authentication methods are documented.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl -H \"Authorization: Bearer $MOVEKIT_API_KEY\" \\\"https://api.movekit.com/v1/embeds\\\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the purchases page (https://movekit.com/account/purchases?from=api#api-keys) and set it in the MOVEKIT_API_KEY\n    environment variable or .env.local file.\ndocs: https://movekit.com/docs/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/movekit-com/authentication/movekit-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fitness
- Animation
- 3D
---
