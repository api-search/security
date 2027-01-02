---
anonymous_access: false
api_key_in: []
api_specs:
- filename: todesktop-openapi-generated.yml
  format: yaml
  label: ToDesktop API
  slug: todesktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todesktop/openapi/_ae-authored/todesktop-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ToDesktop Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToDesktop declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ToDesktop
provider_slug: todesktop
scheme_count: 1
schemes:
- credentials:
  - description: ToDesktop CLI/account tokens.
    kind: account access token
  - description: Active tokens scoped to the target app; cannot grant more permissions than their owner has.
    kind: personal access token (PAT)
  - description: Tokens issued for a ToDesktop user session.
    kind: Firebase ID token
  format: 'Authorization: Bearer <access-token>'
  header: Authorization
  in: header
  name: bearer
  scheme: bearer
  type: http
slug: todesktop-authentication
source_filename: todesktop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.todesktop.com/electron/docs/api\ndocs: https://www.todesktop.com/electron/docs/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <access-token>'\n  credentials:\n  - kind: account access token\n    description: ToDesktop CLI/account tokens.\n  - kind: personal access token (PAT)\n    description: Active tokens scoped to the target app; cannot grant more permissions than their owner has.\n  - kind: Firebase ID token\n    description: Tokens issued for a ToDesktop user session.\npublic_operations:\n- getReleaseStatus\n- getReleaseBuildIds\npermissions:\n- operations:\n  - getBuild\n  - getBuildLabels\n  - getDownloadAccess\n  required: App owner or collaborator with current app access, including read-only access.\n- operations:\n  - setBuildLabel\n  - removeBuildLabel\n  required: App owner or collaborator with build or release permission.\n\
  - operations:\n  - releaseBuild\n  required: App owner or collaborator with release permission; the app programmatic-release setting also applies.\n- operations:\n  - replaceDownloadAccess\n  required: App owner only.\nip_restrictions: 'Account IP restrictions apply to protected endpoints: the request must satisfy the caller allowlist and, for collaborators, the app owner allowlist.'\ncli:\n  env_vars:\n  - TODESKTOP_ACCESS_TOKEN\n  - TODESKTOP_EMAIL\n  source: https://www.todesktop.com/electron/docs/libraries/cli\n"
source_yaml_url: https://artifacts.apis.io/todesktop/authentication/todesktop-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Desktop Applications
- Electron
- Build Automation
- Software Distribution
- Code Signing
- Auto Updates
- Developer Tools
---
