---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Prefix.dev API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: prefix.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: prefix.dev declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: prefix.dev
provider_slug: prefix-dev
scheme_count: 2
schemes:
- access_modes:
  - READ
  - READ_WRITE
  - READ_WRITE_DELETE
  - ALL
  evidence: 'Authenticating with the API Key To authenticate with an API Key, we use the common: Authorization header with a Bearer token.'
  expiry: Every key expires. If you do not set an expiration date, the key expires after 30 days.
  header: Authorization
  how_to_obtain: Generate an API Key via the user interface (User Icon → Settings → API Keys) or via a GraphQL mutation.
  key_prefix: pfx_
  location: header
  management_note: Creating, listing and revoking keys requires a browser session, so these mutations cannot be called with an API key.
  name: API Key
  type: http-bearer
- access_modes:
  - Read
  - Read/write
  - Read/write/delete
  audience: prefix.dev
  docs: https://prefix.dev/docs/prefix/api
  evidence: For CI/CD and cloud workloads, prefer Repository access over storing an API key. It uses OIDC
  location: header
  name: Repository access (trusted publishing)
  providers:
  - GitHub
  - GitLab
  - Google Cloud
  type: oidc
slug: prefix-dev-authentication
source_filename: prefix-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://prefix.dev/docs/prefix/api
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prefix.dev/docs/prefix/api\nsources:\n- https://prefix.dev/docs/prefix/api\n- https://prefix.dev/docs/prefix/graphql_api\ndescription: Authentication methods for Prefix.dev API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authenticating with the API Key To authenticate with an API Key, we use the common: Authorization header with a Bearer token.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API Key via the user interface (User Icon → Settings → API Keys) or via a GraphQL mutation.\n  key_prefix: pfx_\n  access_modes:\n  - READ\n  - READ_WRITE\n  - READ_WRITE_DELETE\n  - ALL\n  expiry: Every key expires. If you do not set an expiration date, the key expires after 30 days.\n  management_note: Creating, listing and revoking keys requires a browser session, so these mutations cannot be called with an API key.\n- type: oidc\n  name:\
  \ Repository access (trusted publishing)\n  location: header\n  evidence: For CI/CD and cloud workloads, prefer Repository access over storing an API key. It uses OIDC\n  providers:\n  - GitHub\n  - GitLab\n  - Google Cloud\n  audience: prefix.dev\n  access_modes:\n  - Read\n  - Read/write\n  - Read/write/delete\n  docs: https://prefix.dev/docs/prefix/api\nnote: No OAuth2 client-credentials or API-key-in-query schemes are documented. pixi-pfx also reads OAuth access tokens written by `pixi auth login` (https://prefix.dev/docs/prefix/pixi-pfx).\ndocs: https://prefix.dev/docs/prefix/api\nanonymous_access: Reads against public channels need no credentials (https://prefix.dev/docs/prefix/graphql_api).\n"
source_yaml_url: https://artifacts.apis.io/prefix-dev/authentication/prefix-dev-authentication.yml
summary_line: 2 schemes
tags:
- Package Hosting
- Conda
- Reproducible Environments
- Supply Chain Security
- Open Source
- Developer Tools
- GraphQL
---
