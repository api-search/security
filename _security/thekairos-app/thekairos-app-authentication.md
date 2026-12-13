---
anonymous_access: false
api_key_in: []
auth_types: []
description: API key authentication using a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kairos Connect Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kairos Connect declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kairos Connect
provider_slug: thekairos-app
scheme_count: 1
schemes:
- evidence: 'Include your API key in the Authorization header as a Bearer token:'
  header: Authorization
  how_to_obtain: Created in Team Settings - Developer by team owners and admins.
  location: header
  name: Bearer token
  scopes:
  - read:tasks
  - write:tasks
  - read:goals
  - write:goals
  - read:comments
  - write:comments
  - read:team
  - read:documents
  - write:documents
  - read:whiteboards
  - write:whiteboards
  - read:forms
  - write:forms
  type: http-bearer
slug: thekairos-app-authentication
source_filename: thekairos-app-authentication.yml
source_heading: Authentication Profile
source_url: https://thekairos.app/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thekairos.app/docs/authentication\nsources:\n- https://thekairos.app/docs/authentication\n- https://thekairos.app/docs\n- https://thekairos.app/docs/quickstart\ndescription: API key authentication using a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Include your API key in the Authorization header as a Bearer token:'\n  location: header\n  header: Authorization\n  scopes:\n  - read:tasks\n  - write:tasks\n  - read:goals\n  - write:goals\n  - read:comments\n  - write:comments\n  - read:team\n  - read:documents\n  - write:documents\n  - read:whiteboards\n  - write:whiteboards\n  - read:forms\n  - write:forms\n  how_to_obtain: Created in Team Settings - Developer by team owners and admins.\ndocs: https://thekairos.app/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/thekairos-app/authentication/thekairos-app-authentication.yml
summary_line: 1 scheme
tags:
- Workspace
- Collaboration
- Finance
- Artificial Intelligence
- Netherlands
---
