---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apidirect-io-account-api-openapi.yml
  format: yaml
  label: apidirect-io Account API
  slug: apidirect-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-account-api-openapi.yml
- filename: apidirect-io-amazon-api-openapi.yml
  format: yaml
  label: apidirect-io Amazon API
  slug: apidirect-io-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-amazon-api-openapi.yml
- filename: apidirect-io-batch-api-openapi.yml
  format: yaml
  label: apidirect-io Batch API
  slug: apidirect-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-batch-api-openapi.yml
- filename: apidirect-io-bluesky-api-openapi.yml
  format: yaml
  label: apidirect-io Bluesky API
  slug: apidirect-io-bluesky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-bluesky-api-openapi.yml
- filename: apidirect-io-facebook-api-openapi.yml
  format: yaml
  label: apidirect-io Facebook API
  slug: apidirect-io-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-facebook-api-openapi.yml
- filename: apidirect-io-forums-api-openapi.yml
  format: yaml
  label: apidirect-io Forums API
  slug: apidirect-io-forums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-forums-api-openapi.yml
- filename: apidirect-io-google-places-api-openapi.yml
  format: yaml
  label: apidirect-io Google Places API
  slug: apidirect-io-google-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-google-places-api-openapi.yml
- filename: apidirect-io-google-search-api-openapi.yml
  format: yaml
  label: apidirect-io Google Search API
  slug: apidirect-io-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-google-search-api-openapi.yml
- filename: apidirect-io-instagram-api-openapi.yml
  format: yaml
  label: apidirect-io Instagram API
  slug: apidirect-io-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-instagram-api-openapi.yml
- filename: apidirect-io-news-api-openapi.yml
  format: yaml
  label: apidirect-io News API
  slug: apidirect-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-news-api-openapi.yml
- filename: apidirect-io-reddit-api-openapi.yml
  format: yaml
  label: apidirect-io Reddit API
  slug: apidirect-io-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-reddit-api-openapi.yml
- filename: apidirect-io-substack-api-openapi.yml
  format: yaml
  label: apidirect-io Substack API
  slug: apidirect-io-substack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-substack-api-openapi.yml
- filename: apidirect-io-threads-api-openapi.yml
  format: yaml
  label: apidirect-io Threads API
  slug: apidirect-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-threads-api-openapi.yml
- filename: apidirect-io-tiktok-api-openapi.yml
  format: yaml
  label: apidirect-io Tik Tok API
  slug: apidirect-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-tiktok-api-openapi.yml
- filename: apidirect-io-trustpilot-api-openapi.yml
  format: yaml
  label: apidirect-io Trustpilot API
  slug: apidirect-io-trustpilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-trustpilot-api-openapi.yml
- filename: apidirect-io-twitter-api-openapi.yml
  format: yaml
  label: apidirect-io Twitter API
  slug: apidirect-io-twitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-twitter-api-openapi.yml
- filename: apidirect-io-youtube-api-openapi.yml
  format: yaml
  label: apidirect-io YouTube API
  slug: apidirect-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-youtube-api-openapi.yml
- filename: apidirect-io-linked-in-api-openapi.yml
  format: yaml
  label: apidirect-io Linked In API
  slug: apidirect-io-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-linked-in-api-openapi.yml
- filename: apidirect-io-truthsocial-api-openapi.yml
  format: yaml
  label: apidirect-io Truthsocial API
  slug: apidirect-io-truthsocial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidirect-io/openapi/apidirect-io-truthsocial-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: apidirect-io Authentication
name_suffix: Authentication
oauth_flows: []
overview: apidirect-io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: apidirect-io
provider_slug: apidirect-io
scheme_count: 1
schemes:
- description: API key required for all requests. Keys follow the format ak_live_ followed by a random string.
  in: header
  key_prefix: ak_live_
  name: X-API-Key
  type: apiKey
slug: apidirect-io-authentication
source_filename: apidirect-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://apidirect.io/docs/authentication\ndocs: https://apidirect.io/docs/api-keys\nsee_also:\n  - https://apidirect.io/docs/authentication\n  - https://apidirect.io/docs/spending-limits\nschemes:\n  - type: apiKey\n    name: X-API-Key\n    in: header\n    description: API key required for all requests. Keys follow the format ak_live_ followed by a random string.\n    key_prefix: ak_live_\nkey_management:\n  channel: dashboard\n  management_api: false\n  management_api_note: The docs direct all key management to the dashboard API Keys page, and the published contract has no key-management operation (the Account API exposes only /v1/time). Owner-confirmed 2026-12-17.\n  max_active_keys: 64\n  max_keys_text: Each account can have up to 64 API keys.\n  shown_once: true\n  expiry: none-documented\n  expiry_note: The docs state no expiry and no developer-chosen expiry option. The owner (2026-12-17) says keys are valid until revoked;\
  \ that statement is not on a published page, so it is recorded here as owner-attested only.\n  rotation:\n    mode: manual\n    text: Rotate keys periodically - Create a new key, update your application, then delete the old key.\n    source: https://apidirect.io/docs/api-keys\n  disable:\n    text: Revoking a key disables it immediately. Revoked keys can be re-enabled later from the dashboard.\n    reversible: true\n  delete:\n    text: Deleting a key permanently removes it. This cannot be undone.\n    reversible: false\n  shared_account_controls:\n    text: All keys share the same account balance, usage limits, and spending limits.\n    source: https://apidirect.io/docs/api-keys\n  scoping:\n    endpoint_scoping: none-documented\n    ip_allowlisting: none-documented\n    note: No per-key scope or IP restriction is documented; every key draws on the shared account.\nerrors:\n  - status: 401\n    code: missing_api_key\n  - status: 401\n    code: invalid_api_key\n  - status: 403\n    code:\
  \ account_blocked\nalternate_access:\n  - name: x402\n    description: Pay per request in USDC with x402, no account or API key.\n    docs: https://x402.apidirect.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/apidirect-io/authentication/apidirect-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social
- Social Listening
- Real-Time
- Media
---
