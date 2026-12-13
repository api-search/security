---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication uses personal API keys sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Splot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Splot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Splot
provider_slug: splot-health
scheme_count: 1
schemes:
- evidence: "Every request carries a personal API key as a bearer token:\n\n```sh\ncurl https://app.splot.health/v1/meals \\\n  -H \"Authorization: Bearer $SPLOT_API_KEY\"\n```"
  header: Authorization
  how_to_obtain: Create a key in the app under **Account → API Keys**; keys start with `splot_pat_` and can be configured with a name, permission, and duration.
  location: header
  name: Bearer
  type: http-bearer
slug: splot-health-authentication
source_filename: splot-health-authentication.yml
source_heading: Authentication Profile
source_url: https://splot.health/docs/api/authentication.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://splot.health/docs/api/authentication.md\nsources:\n- https://splot.health/docs/api/authentication.md\n- https://splot.health/docs/api/authentication\n- https://splot.health/docs/app/getting-started.md\n- https://splot.health/docs/api/quickstart.md\ndescription: Authentication uses personal API keys sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"Every request carries a personal API key as a bearer token:\\n\\n```sh\\ncurl https://app.splot.health/v1/meals \\\\\\n  -H \\\"Authorization:\\\n    \\ Bearer $SPLOT_API_KEY\\\"\\n```\"\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the app under **Account → API Keys**; keys start with `splot_pat_` and can be configured with a name, permission,\n    and duration.\nnote: No OAuth2, API‑key query, body, or other authentication schemes\
  \ are documented.\ndocs: https://splot.health/docs/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/splot-health/authentication/splot-health-authentication.yml
summary_line: 1 scheme
tags:
- Health
- Fitness
- Nutrition
- Tracking
- Wellness
---
