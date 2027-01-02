---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flashdrive-openapi-generated.yml
  format: yaml
  label: FlashDrive API
  slug: flashdrive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdrive/openapi/_ae-authored/flashdrive-openapi-generated.yml
auth_types: []
description: Authentication is performed by sending a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FlashDrive Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlashDrive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FlashDrive
provider_slug: flashdrive
scheme_count: 2
schemes:
- evidence: 'Send the credential as a bearer token: `Authorization: Bearer <credential>`.'
  header: Authorization
  location: header
  name: Workspace API key
  type: http-bearer
- evidence: 'Send the credential as a bearer token: `Authorization: Bearer <credential>`.'
  header: Authorization
  location: header
  name: User access token
  type: http-bearer
slug: flashdrive-authentication
source_filename: flashdrive-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.flashdrive.space/raw/platform/api-keys.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.flashdrive.space/raw/platform/api-keys.md\nsources:\n- https://docs.flashdrive.space/raw/platform/api-keys.md\n- https://docs.flashdrive.space/raw/reference/authentication.md\n- https://docs.flashdrive.space/raw/cli/quickstart.md\n- https://docs.flashdrive.space/raw/getting-started/find-files.md\ndescription: Authentication is performed by sending a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Workspace API key\n  evidence: 'Send the credential as a bearer token: `Authorization: Bearer <credential>`.'\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: User access token\n  evidence: 'Send the credential as a bearer token: `Authorization: Bearer <credential>`.'\n  location: header\n  header: Authorization\nnote: No OAuth2 flows are described on the referenced pages.\ndocs: https://docs.flashdrive.space/raw/platform/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/flashdrive/authentication/flashdrive-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Storage
- Artificial Intelligence
- Collaboration
- Real-Time
---
