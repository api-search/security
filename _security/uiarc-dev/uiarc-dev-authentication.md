---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes published on Arc UI documentation pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Arc UI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arc UI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Arc UI
provider_slug: uiarc-dev
scheme_count: 1
schemes:
- evidence: '"headers": { "Authorization": "Bearer ${ARC_PRO_TOKEN}" }'
  header: Authorization
  how_to_obtain: Create a token in your account and set it in the environment (or .env.local).
  location: header
  name: ARC_PRO_TOKEN
  type: http-bearer
slug: uiarc-dev-authentication
source_filename: uiarc-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://uiarc.dev/components/blocks/api-keys/markdown
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://uiarc.dev/components/blocks/api-keys/markdown\nsources:\n- https://uiarc.dev/components/blocks/api-keys/markdown\n- https://uiarc.dev/guides/onboarding-flows\n- https://uiarc.dev/docs/ai\n- https://uiarc.dev/components/onboarding-checklist/markdown\ndescription: Authentication schemes published on Arc UI documentation pages.\nschemes:\n- type: http-bearer\n  name: ARC_PRO_TOKEN\n  evidence: '\"headers\": { \"Authorization\": \"Bearer ${ARC_PRO_TOKEN}\" }'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in your account and set it in the environment (or .env.local).\ndocs: https://uiarc.dev/components/blocks/api-keys/markdown\n"
source_yaml_url: https://artifacts.apis.io/uiarc-dev/authentication/uiarc-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- UI
- React
- Component Library
- AI Agents
---
