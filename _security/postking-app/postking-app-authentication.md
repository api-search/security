---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postking-app-agent-api-openapi.yml
  format: yaml
  label: PostKing Agent API
  slug: postking-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postking-app/openapi/postking-app-agent-api-openapi.yml
auth_types: []
description: Authentication for PostKing API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostKing Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostKing declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostKing
provider_slug: postking-app
scheme_count: 1
schemes:
- evidence: 'Keys start with pk_live_ . Send it as a bearer token:'
  header: Authorization
  how_to_obtain: Create a key in the dashboard ( /dashboard/account/api-keys ), copy the full key shown once, and use it as the bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: postking-app-authentication
source_filename: postking-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.postking.app/api-cli/api-keys
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.postking.app/api-cli/api-keys\nsources:\n- https://docs.postking.app/api-cli/api-keys\n- https://docs.postking.app/getting-started/connect-social-accounts\n- https://docs.postking.app/getting-started/onboard-your-brand\n- https://docs.postking.app/getting-started/what-is-postking\ndescription: Authentication for PostKing API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Keys start with pk_live_ . Send it as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the dashboard ( /dashboard/account/api-keys ), copy the full key shown once, and use it as the bearer token.\ndocs: https://docs.postking.app/api-cli/api-keys\n"
source_yaml_url: https://artifacts.apis.io/postking-app/authentication/postking-app-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Content Automation
- Social Media
- Artificial Intelligence
- Marketing
---
