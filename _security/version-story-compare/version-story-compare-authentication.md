---
anonymous_access: false
api_key_in: []
api_specs:
- filename: version-story-compare-api-keys-api-openapi.yml
  format: yaml
  label: Version Story Api Keys API
  slug: version-story-compare-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-api-keys-api-openapi.yml
- filename: version-story-compare-compare-api-openapi.yml
  format: yaml
  label: Version Story Compare API
  slug: version-story-compare-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-compare-api-openapi.yml
- filename: version-story-compare-create-api-openapi.yml
  format: yaml
  label: Version Story Create API
  slug: version-story-compare-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-create-api-openapi.yml
- filename: version-story-compare-documents-api-openapi.yml
  format: yaml
  label: Version Story Documents API
  slug: version-story-compare-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-documents-api-openapi.yml
- filename: version-story-compare-edit-api-openapi.yml
  format: yaml
  label: Version Story Edit API
  slug: version-story-compare-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-edit-api-openapi.yml
- filename: version-story-compare-files-api-openapi.yml
  format: yaml
  label: Version Story Files API
  slug: version-story-compare-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-files-api-openapi.yml
- filename: version-story-compare-health-api-openapi.yml
  format: yaml
  label: Version Story Health API
  slug: version-story-compare-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-health-api-openapi.yml
- filename: version-story-compare-merge-api-openapi.yml
  format: yaml
  label: Version Story Merge API
  slug: version-story-compare-merge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-merge-api-openapi.yml
- filename: version-story-compare-reference-api-openapi.yml
  format: yaml
  label: Version Story Reference API
  slug: version-story-compare-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/version-story-compare/openapi/version-story-compare-reference-api-openapi.yml
auth_types: []
description: Version Story uses API keys as bearer tokens in the Authorization header. Keys are created via the Developer page or obtained through an OAuth 2.0 authorization‑code flow with PKCE for coding agents.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Version Story Authentication
name_suffix: Authentication
oauth_flows: []
overview: Version Story declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Version Story
provider_slug: version-story-compare
scheme_count: 2
schemes:
- evidence: Every request carries an API key as a bearer token in the `Authorization` header.
  header: Authorization
  how_to_obtain: Create a key on the Developer page (app.versionstory.com/developer) or have a coding agent obtain one via the OAuth authorization code flow with PKCE.
  location: header
  name: API key
  type: apiKey
- authorize_url: https://app.versionstory.com/developer/authorize
  evidence: Under the hood it is the OAuth authorization code flow with PKCE, for a native app on a loopback address
  flows:
  - authorization_code
  how_to_obtain: A coding agent opens the authorize URL, the user signs in and allows the request, then the agent redeems the one‑time code at `POST https://api.versionstory.com/v1/api-keys` with the code, code_verifier and redirect_uri.
  name: Coding‑agent OAuth
  type: oauth2
slug: version-story-compare-authentication
source_filename: version-story-compare-authentication.yml
source_heading: Authentication Profile
source_url: https://www.versionstory.com/developers/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.versionstory.com/developers/authentication.md\nsources:\n- https://www.versionstory.com/developers/authentication.md\n- https://www.versionstory.com/developers/authentication\n- https://www.versionstory.com/developers/quickstart.md\n- https://www.versionstory.com/help/slack-agent-setup.md\ndescription: Version Story uses API keys as bearer tokens in the Authorization header. Keys are created via the Developer page or obtained through\n  an OAuth 2.0 authorization‑code flow with PKCE for coding agents.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Every request carries an API key as a bearer token in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on the Developer page (app.versionstory.com/developer) or have a coding agent obtain one via the OAuth authorization\n    code flow with PKCE.\n- type: oauth2\n\
  \  name: Coding‑agent OAuth\n  evidence: Under the hood it is the OAuth authorization code flow with PKCE, for a native app on a loopback address\n  flows:\n  - authorization_code\n  authorize_url: https://app.versionstory.com/developer/authorize\n  how_to_obtain: A coding agent opens the authorize URL, the user signs in and allows the request, then the agent redeems the one‑time code at\n    `POST https://api.versionstory.com/v1/api-keys` with the code, code_verifier and redirect_uri.\ndocs: https://www.versionstory.com/developers/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/version-story-compare/authentication/version-story-compare-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Document-Comparison
- Redlining
- Legal Tech
- Microsoft Word
- PDF
- Version Control
- MCP
---
