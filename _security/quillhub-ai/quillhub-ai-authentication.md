---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quillhub-ai-account-api-openapi.yml
  format: yaml
  label: QuillHub Account API
  slug: quillhub-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-account-api-openapi.yml
- filename: quillhub-ai-ai-knowledge-api-openapi.yml
  format: yaml
  label: QuillHub AI Knowledge API
  slug: quillhub-ai-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-ai-knowledge-api-openapi.yml
- filename: quillhub-ai-desktop-api-openapi.yml
  format: yaml
  label: QuillHub Desktop API
  slug: quillhub-ai-desktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-desktop-api-openapi.yml
- filename: quillhub-ai-public-api-openapi.yml
  format: yaml
  label: QuillHub Public API
  slug: quillhub-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-public-api-openapi.yml
- filename: quillhub-ai-transcriptions-api-openapi.yml
  format: yaml
  label: QuillHub Transcriptions API
  slug: quillhub-ai-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-transcriptions-api-openapi.yml
- filename: quillhub-ai-workspaces-api-openapi.yml
  format: yaml
  label: QuillHub Workspaces API
  slug: quillhub-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quillhub-ai/openapi/quillhub-ai-workspaces-api-openapi.yml
auth_types: []
description: QuillHub uses static Bearer tokens — create and rotate them from the Developers dashboard.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QuillHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuillHub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: QuillHub
provider_slug: quillhub-ai
scheme_count: 1
schemes:
- evidence: QuillHub uses static Bearer tokens — create and rotate them from the Developers dashboard.
  header: Authorization
  how_to_obtain: Create a key in the Developers dashboard, copy the plaintext value (shown only once), and store it in an environment variable.
  location: header
  name: Bearer
  type: http-bearer
slug: quillhub-ai-authentication
source_filename: quillhub-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://quillhub.ai/en/docs/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://quillhub.ai/en/docs/authentication\nsources:\n- https://quillhub.ai/en/docs/authentication\n- https://quillhub.ai/en/account/api-keys\n- https://quillhub.ai/en/docs/quickstart\n- https://quillhub.ai/en/blog/ai-transcription-for-customer-success-teams-onboarding-calls-qbrs-renewal-signals\ndescription: QuillHub uses static Bearer tokens — create and rotate them from the Developers dashboard.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: QuillHub uses static Bearer tokens — create and rotate them from the Developers dashboard.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the Developers dashboard, copy the plaintext value (shown only once), and store it in an environment variable.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://quillhub.ai/en/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/quillhub-ai/authentication/quillhub-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Transcription
- Artificial Intelligence
- Audio
- Video
---
