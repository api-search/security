---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Patchlog API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Patchlog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patchlog declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Patchlog
provider_slug: patchlog-io
scheme_count: 1
schemes:
- evidence: Point your client at that URL with your API token as a bearer token.
  header: Authorization
  how_to_obtain: Generate an API token in Settings
  location: header
  name: Bearer token
  type: http-bearer
slug: patchlog-io-authentication
source_filename: patchlog-io-authentication.yml
source_heading: Authentication Profile
source_url: https://patchlog.io/blog/publish-changelog-from-claude-code-cursor-mcp
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://patchlog.io/blog/publish-changelog-from-claude-code-cursor-mcp\nsources:\n- https://patchlog.io/blog/publish-changelog-from-claude-code-cursor-mcp\ndescription: Authentication for Patchlog API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Point your client at that URL with your API token as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API token in Settings\ndocs: https://patchlog.io/blog/publish-changelog-from-claude-code-cursor-mcp\n"
source_yaml_url: https://artifacts.apis.io/patchlog-io/authentication/patchlog-io-authentication.yml
summary_line: 1 scheme
tags:
- Changelog
- Widgets
- Integration
---
