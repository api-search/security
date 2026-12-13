---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rock8-cloud-openapi-generated.yml
  format: yaml
  label: Rock8Cloud API
  slug: rock8-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rock8-cloud/openapi/_ae-authored/rock8-cloud-openapi-generated.yml
auth_types: []
description: Authentication methods for Rock8Cloud as documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rock8Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rock8Cloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rock8Cloud
provider_slug: rock8-cloud
scheme_count: 1
schemes:
- evidence: 'send it as `Authorization: Bearer vhk_...`.'
  header: Authorization
  how_to_obtain: User creates a key in the dashboard under Settings > API Keys > New key and copies the `vhk_...` token.
  location: header
  name: API Key
  type: http-bearer
slug: rock8-cloud-authentication
source_filename: rock8-cloud-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rock8.cloud/docs/guides/api-keys.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rock8.cloud/docs/guides/api-keys.md\nsources:\n- https://docs.rock8.cloud/docs/guides/api-keys.md\n- https://app.rock8.cloud/.well-known/oauth-protected-resource\n- https://app.rock8.cloud/.well-known/oauth-authorization-server\n- https://rock8.cloud/.well-known/agent-skills/rock8cloud-setup/SKILL.md\ndescription: Authentication methods for Rock8Cloud as documented.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'send it as `Authorization: Bearer vhk_...`.'\n  location: header\n  header: Authorization\n  how_to_obtain: User creates a key in the dashboard under Settings > API Keys > New key and copies the `vhk_...` token.\ndocs: https://docs.rock8.cloud/docs/guides/api-keys.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/rock8-cloud/authentication/rock8-cloud-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI-native
- Cloud Platform
- Deployment
- Code Review
---
