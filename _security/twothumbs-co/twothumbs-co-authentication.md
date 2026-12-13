---
anonymous_access: false
api_key_in: []
auth_types: []
description: TwoThumbs authentication uses an API key provided as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TwoThumbs Authentication
name_suffix: Authentication
oauth_flows: []
overview: TwoThumbs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TwoThumbs
provider_slug: twothumbs-co
scheme_count: 1
schemes:
- evidence: bearer_token_env_var = "TWOTHUMBS_API_KEY"
  header: Authorization
  how_to_obtain: Store the key as a masked secret named TWOTHUMBS_API_KEY and provide it via the Authorization header as a bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: twothumbs-co-authentication
source_filename: twothumbs-co-authentication.yml
source_heading: Authentication Profile
source_url: https://twothumbs.co/docs.html
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://twothumbs.co/docs.html\nsources:\n- https://twothumbs.co/docs.html\ndescription: TwoThumbs authentication uses an API key provided as a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: bearer_token_env_var = \"TWOTHUMBS_API_KEY\"\n  location: header\n  header: Authorization\n  how_to_obtain: Store the key as a masked secret named TWOTHUMBS_API_KEY and provide it via the Authorization header as a bearer token.\ndocs: https://twothumbs.co/docs.html\n"
source_yaml_url: https://artifacts.apis.io/twothumbs-co/authentication/twothumbs-co-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Human Testing
- Platform
- Automation
- Verification
---
