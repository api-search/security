---
anonymous_access: false
api_key_in: []
api_specs:
- filename: weydub-com-openapi-generated.yml
  format: yaml
  label: Weydub API
  slug: weydub-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weydub-com/openapi/_ae-authored/weydub-com-openapi-generated.yml
auth_types: []
description: Weydub API uses a custom header‑based authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Weydub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Weydub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Weydub
provider_slug: weydub-com
scheme_count: 1
schemes:
- evidence: Weydub API requests use AppKey and AppSign headers. Keep AppSecret server-side only.
  header: AppKey
  how_to_obtain: AppKey is issued to your Weydub account; AppSecret is kept server‑side and used to compute the AppSign header.
  location: header
  name: AppKey/AppSign
  type: other
slug: weydub-com-authentication
source_filename: weydub-com-authentication.yml
source_heading: Authentication Profile
source_url: https://weydub.com/docs/api/auth-and-signing.html
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://weydub.com/docs/api/auth-and-signing.html\nsources:\n- https://weydub.com/docs/api/auth-and-signing.html\n- https://weydub.com/docs/api/auth-and-signing.md\n- https://weydub.com/docs/api/quickstart.html\n- https://weydub.com/docs/api/quickstart.md\ndescription: Weydub API uses a custom header‑based authentication scheme.\nschemes:\n- type: other\n  name: AppKey/AppSign\n  evidence: Weydub API requests use AppKey and AppSign headers. Keep AppSecret server-side only.\n  location: header\n  header: AppKey\n  how_to_obtain: AppKey is issued to your Weydub account; AppSecret is kept server‑side and used to compute the AppSign header.\nnote: AppSign is computed as md5(md5(request_body) + AppSecret) and sent in the AppSign header together with AppKey.\ndocs: https://weydub.com/docs/api/auth-and-signing.html\n"
source_yaml_url: https://artifacts.apis.io/weydub-com/authentication/weydub-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Media Localization
- Video Processing
- Subtitle Generation
- Image Translation
---
