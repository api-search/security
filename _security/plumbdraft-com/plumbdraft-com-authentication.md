---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plumbdraft-com-compile-api-openapi.yml
  format: yaml
  label: PlumbDraft Compile API
  slug: plumbdraft-com-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-compile-api-openapi.yml
- filename: plumbdraft-com-ergonomics-api-openapi.yml
  format: yaml
  label: PlumbDraft Ergonomics API
  slug: plumbdraft-com-ergonomics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-ergonomics-api-openapi.yml
- filename: plumbdraft-com-export-api-openapi.yml
  format: yaml
  label: PlumbDraft Export API
  slug: plumbdraft-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-export-api-openapi.yml
- filename: plumbdraft-com-sketch-to-plan-api-openapi.yml
  format: yaml
  label: PlumbDraft Sketch To Plan API
  slug: plumbdraft-com-sketch-to-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-sketch-to-plan-api-openapi.yml
- filename: plumbdraft-com-takeoff-api-openapi.yml
  format: yaml
  label: PlumbDraft Takeoff API
  slug: plumbdraft-com-takeoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbdraft-com/openapi/plumbdraft-com-takeoff-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PlumbDraft Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlumbDraft secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PlumbDraft
provider_slug: plumbdraft-com
scheme_count: 1
schemes:
- bearerFormat: pd_live_...
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/plumbdraft-com-openapi.json
  type: http
slug: plumbdraft-com-authentication
source_filename: plumbdraft-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/plumbdraft-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pd_live_...\n  sources:\n  - openapi/plumbdraft-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/plumbdraft-com/authentication/plumbdraft-com-authentication.yml
summary_line: http · 1 scheme
tags:
- CAD
- Floor Plans
- Construction Materials
- Homeowners
- Remodelers
---
