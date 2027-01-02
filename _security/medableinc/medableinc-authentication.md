---
anonymous_access: false
api_key_in: []
api_specs:
- filename: medableinc-openapi-generated.yml
  format: yaml
  label: Medable API
  slug: medableinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medableinc/openapi/_ae-authored/medableinc-openapi-generated.yml
auth_types: []
description: Authentication methods for Medable Cortex API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Medable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Medable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Medable
provider_slug: medableinc
scheme_count: 2
schemes:
- evidence: '''Medable-Client-Key'': apiKey'
  header: Medable-Client-Key
  how_to_obtain: Generate an API key in the Medable org Settings → Apps page (see Generate an API key).
  location: header
  name: Medable-Client-Key
  type: apiKey
- evidence: Applications can leverage JSON Web Tokens (JWT) to access Cortex.
  header: Authorization
  how_to_obtain: Generate a JWT using the app's RSA key pair after creating the app (see Token Authentication and Scoping).
  location: header
  name: Bearer
  type: http-bearer
slug: medableinc-authentication
source_filename: medableinc-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.medable.com/getting-started/cortex-user-guide/gen-api-key.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.medable.com/getting-started/cortex-user-guide/gen-api-key.md\nsources:\n- https://docs.medable.com/getting-started/cortex-user-guide/gen-api-key.md\n- https://docs.medable.com/getting-started/cortex-user-guide/authentication.md\n- https://docs.medable.com/getting-started/cortex-user-guide/two-factor-auth.md\n- https://docs.medable.com/getting-started/llms.txt\ndescription: Authentication methods for Medable Cortex API\nschemes:\n- type: apiKey\n  name: Medable-Client-Key\n  evidence: '''Medable-Client-Key'': apiKey'\n  location: header\n  header: Medable-Client-Key\n  how_to_obtain: Generate an API key in the Medable org Settings → Apps page (see Generate an API key).\n- type: http-bearer\n  name: Bearer\n  evidence: Applications can leverage JSON Web Tokens (JWT) to access Cortex.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a JWT using the\
  \ app's RSA key pair after creating the app (see Token Authentication and Scoping).\nnote: No OAuth2 flows, explicit token URLs, or additional scopes are documented on the provided pages.\ndocs: https://docs.medable.com/getting-started/cortex-user-guide/gen-api-key.md\n"
source_yaml_url: https://artifacts.apis.io/medableinc/authentication/medableinc-authentication.yml
summary_line: 2 schemes
tags:
- Clinical Trials
- eCOA
- Decentralized Clinical Trials
- Pharma
- Biotechnology
- CRO
---
