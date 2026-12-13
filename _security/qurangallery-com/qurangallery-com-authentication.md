---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Quran Gallery API uses personal API keys sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Quran Gallery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quran Gallery declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Quran Gallery
provider_slug: qurangallery-com
scheme_count: 1
schemes:
- evidence: 'When you send it in the Authorization: Bearer ... header on a request to Quran Gallery, the server treats the request as if you made it.'
  header: Authorization
  how_to_obtain: Generate a personal API key from the Developers page in your account; the full key is shown once and must be stored securely.
  location: header
  name: API key
  type: http-bearer
slug: qurangallery-com-authentication
source_filename: qurangallery-com-authentication.yml
source_heading: Authentication Profile
source_url: https://qurangallery.com/docs/accounts
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://qurangallery.com/docs/accounts\nsources:\n- https://qurangallery.com/docs/accounts\n- https://qurangallery.com/docs/accounts/two-factor-authentication\n- https://qurangallery.com/docs/accounts/api-keys\n- https://qurangallery.com/docs/prayer/prayer-times-api\ndescription: Authentication for Quran Gallery API uses personal API keys sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'When you send it in the Authorization: Bearer ... header on a request to Quran Gallery, the server treats the request as if you made\n    it.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal API key from the Developers page in your account; the full key is shown once and must be stored securely.\ndocs: https://qurangallery.com/docs/accounts\n"
source_yaml_url: https://artifacts.apis.io/qurangallery-com/authentication/qurangallery-com-authentication.yml
summary_line: 1 scheme
tags:
- Quran
- Islamic Library
- Translation
- Tafsir
- Adhkar
- Prayer Times
- Recitation
---
