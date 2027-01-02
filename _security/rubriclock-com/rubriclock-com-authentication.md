---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rubriclock-com-openapi-generated.yml
  format: yaml
  label: RubricLock - Veyra API
  slug: rubriclock-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubriclock-com/openapi/_ae-authored/rubriclock-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for RubricLock - Veyra API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RubricLock - Veyra Authentication
name_suffix: Authentication
oauth_flows: []
overview: RubricLock - Veyra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RubricLock - Veyra
provider_slug: rubriclock-com
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer $VEYRA_API_KEY"'
  header: Authorization
  how_to_obtain: Create a key under API keys and save the secret as VEYRA_API_KEY.
  location: header
  name: Bearer
  type: http-bearer
slug: rubriclock-com-authentication
source_filename: rubriclock-com-authentication.yml
source_heading: Authentication Profile
source_url: https://rubriclock.com/developers/docs/quickstart
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rubriclock.com/developers/docs/quickstart\nsources:\n- https://rubriclock.com/developers/docs/quickstart\ndescription: Authentication schemes for RubricLock - Veyra API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer $VEYRA_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key under API keys and save the secret as VEYRA_API_KEY.\ndocs: https://rubriclock.com/developers/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/rubriclock-com/authentication/rubriclock-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Text Detection
- Academic Tools
- Assignment Grading
- Exam Prep
- Developers
---
