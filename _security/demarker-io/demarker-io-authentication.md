---
anonymous_access: false
api_key_in: []
api_specs:
- filename: demarker-io-account-api-openapi.yml
  format: yaml
  label: Demarker Account API
  slug: demarker-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-account-api-openapi.yml
- filename: demarker-io-jobs-api-openapi.yml
  format: yaml
  label: Demarker Jobs API
  slug: demarker-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-jobs-api-openapi.yml
- filename: demarker-io-scan-api-openapi.yml
  format: yaml
  label: Demarker Scan API
  slug: demarker-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-scan-api-openapi.yml
- filename: demarker-io-upload-api-openapi.yml
  format: yaml
  label: Demarker Upload API
  slug: demarker-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-upload-api-openapi.yml
- filename: demarker-io-webhooks-api-openapi.yml
  format: yaml
  label: Demarker Webhooks API
  slug: demarker-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demarker-io/openapi/demarker-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Demarker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Demarker secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Demarker
provider_slug: demarker-io
scheme_count: 1
schemes:
- description: Bearer sk_live_... key. Create one at /app/settings/api (Settings, API) while signed in; it is shown once.
  docs_text: Create a key under Settings, API (sign-in required), then authenticate with it as a Bearer sk_live_ key. The key is shown once, so store it safely.
  key_prefix: sk_live_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/demarker-io-openapi.yml
  - https://demarker.io/developers
  type: http
slug: demarker-io-authentication
source_filename: demarker-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://demarker.io/developers\ndocs: https://demarker.io/developers\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  key_prefix: sk_live_\n  description: Bearer sk_live_... key. Create one at /app/settings/api (Settings, API) while signed in; it is shown once.\n  docs_text: \"Create a key under Settings, API (sign-in required), then authenticate with it as a Bearer sk_live_ key. The key is shown once, so store it safely.\"\n  sources:\n  - openapi/demarker-io-openapi.yml\n  - https://demarker.io/developers\nunauthenticated_operations:\n- operation: scanImage\n  note: \"POST /api/v1/scan is a keyless scan (docs: 'free, no key'); poll GET /api/v1/scan/{id} with the secret token in the X-Claim-Token header.\"\n- operation: getScan\n  note: Authorised by the X-Claim-Token returned from scanImage, not by an API key.\nkey_lifecycle:\n  note: \"Error catalog documents revoked (API_KEY_REVOKED,\
  \ 403) and expired keys (API_KEY_EXPIRED, 403: 'Expired keys cannot be renewed'). Creating a key requires a verified email and accepting the API terms (developers quickstart).\"\n  source: https://demarker.io/api/v1/errors\n"
source_yaml_url: https://artifacts.apis.io/demarker-io/authentication/demarker-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Image Processing
- Watermark Removal
- Metadata
- Content Provenance
- MCP
---
