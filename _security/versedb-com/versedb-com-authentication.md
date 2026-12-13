---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for VerseDB API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VerseDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: VerseDB declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VerseDB
provider_slug: versedb-com
scheme_count: 2
schemes:
- evidence: Send a personal access token as a Bearer header, and keep it secret.
  header: Authorization
  how_to_obtain: Create a token at https://versedb.com/my/apps/custom/create
  location: header
  name: Bearer
  type: http-bearer
- authorize_url: https://versedb.com/connect
  evidence: Get a read-only token for a member's account through an OAuth 2.0 authorization-code flow with PKCE.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Send the member to the authorize URL with required PKCE parameters, then exchange the returned code at POST https://versedb.com/api/v1/connect/token to receive a Bearer token.
  location: header
  name: VerseDB Connect
  scopes:
  - read:public
  - read:showcase
  type: oauth2
slug: versedb-com-authentication
source_filename: versedb-com-authentication.yml
source_heading: Authentication Profile
source_url: https://versedb.com/api/docs/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://versedb.com/api/docs/authentication\nsources:\n- https://versedb.com/api/docs/authentication\n- https://versedb.com/api/docs/connect\n- https://versedb.com/api/docs/connect-to-versedb\n- https://versedb.com/support/api/getting-started-with-the-versedb-api\ndescription: Authentication methods for VerseDB API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send a personal access token as a Bearer header, and keep it secret.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token at https://versedb.com/my/apps/custom/create\n- type: oauth2\n  name: VerseDB Connect\n  evidence: Get a read-only token for a member's account through an OAuth 2.0 authorization-code flow with PKCE.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://versedb.com/connect\n  scopes:\n  - read:public\n  - read:showcase\n\
  \  how_to_obtain: Send the member to the authorize URL with required PKCE parameters, then exchange the returned code at POST https://versedb.com/api/v1/connect/token\n    to receive a Bearer token.\ndocs: https://versedb.com/api/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/versedb-com/authentication/versedb-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Comics
- Manga
- Database
- Community
- Collection Tracker
---
