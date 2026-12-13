---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CrabNebula Authentication
name_suffix: Authentication
oauth_flows: []
overview: CrabNebula declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CrabNebula
provider_slug: crabnebula
scheme_count: 1
schemes:
- description: An API key is used to authenticate to the Cloud Platform when using the CLI; created in Cloud Platform Settings with a name, an expiration and a scope.
  in: environment variable / --api-key CLI flag
  name: CN_API_KEY
  type: apiKey
slug: crabnebula-authentication
source_filename: crabnebula-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CrabNebula authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://docs.crabnebula.dev/cloud/org-management/create-api-key\ndocs: https://docs.crabnebula.dev/cloud/org-management/create-api-key\nschemes:\n- type: apiKey\n  name: CN_API_KEY\n  in: environment variable / --api-key CLI flag\n  description: An API key is used to authenticate to the Cloud Platform when using the CLI; created in Cloud Platform Settings with a name, an expiration and a scope.\n"
source_yaml_url: https://artifacts.apis.io/crabnebula/authentication/crabnebula-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Tauri
- Desktop Applications
- Software Distribution
- Auto Updates
- Developer Tools
- Rust
---
