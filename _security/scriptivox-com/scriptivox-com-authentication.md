---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scriptivox-com-account-api-openapi.yml
  format: yaml
  label: Scriptivox Account API
  slug: scriptivox-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-account-api-openapi.yml
- filename: scriptivox-com-discovery-api-openapi.yml
  format: yaml
  label: Scriptivox Discovery API
  slug: scriptivox-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-discovery-api-openapi.yml
- filename: scriptivox-com-feedback-api-openapi.yml
  format: yaml
  label: Scriptivox Feedback API
  slug: scriptivox-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-feedback-api-openapi.yml
- filename: scriptivox-com-status-api-openapi.yml
  format: yaml
  label: Scriptivox Status API
  slug: scriptivox-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-status-api-openapi.yml
- filename: scriptivox-com-transcriptions-api-openapi.yml
  format: yaml
  label: Scriptivox Transcriptions API
  slug: scriptivox-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-transcriptions-api-openapi.yml
- filename: scriptivox-com-uploads-api-openapi.yml
  format: yaml
  label: Scriptivox Uploads API
  slug: scriptivox-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-uploads-api-openapi.yml
- filename: scriptivox-com-webhooks-api-openapi.yml
  format: yaml
  label: Scriptivox Webhooks API
  slug: scriptivox-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Scriptivox API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scriptivox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scriptivox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scriptivox
provider_slug: scriptivox-com
scheme_count: 2
schemes:
- evidence: Every Scriptivox API request is authenticated with an API key.
  header: Authorization
  how_to_obtain: Create a key at https://platform.scriptivox.com/keys. The key looks like sk_live_ followed by 48 hexadecimal characters and is shown once at creation.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Two headers are accepted. They are equivalent, so pick one: http Authorization: REDACTED_STRIPE_KEY... http X-Api-Key: REDACTED_STRIPE_KEY...'
  header: X-Api-Key
  how_to_obtain: Create a key at https://platform.scriptivox.com/keys. The key looks like sk_live_ followed by 48 hexadecimal characters and is shown once at creation.
  location: header
  name: API Key (X-Api-Key)
  type: apiKey
slug: scriptivox-com-authentication
source_filename: scriptivox-com-authentication.yml
source_heading: Authentication Profile
source_url: https://platform.scriptivox.com/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://platform.scriptivox.com/docs/authentication\nsources:\n- https://platform.scriptivox.com/docs/authentication\n- https://www.scriptivox.com/auth.md\n- https://www.scriptivox.com/.well-known/oauth-protected-resource\n- https://www.scriptivox.com/.well-known/oauth-authorization-server\ndescription: Authentication methods for Scriptivox API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every Scriptivox API request is authenticated with an API key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key at https://platform.scriptivox.com/keys. The key looks like sk_live_ followed by 48 hexadecimal characters and is\n    shown once at creation.\n- type: apiKey\n  name: API Key (X-Api-Key)\n  evidence: 'Two headers are accepted. They are equivalent, so pick one: http Authorization: REDACTED_STRIPE_KEY... http X-Api-Key: REDACTED_STRIPE_KEY...'\n  location:\
  \ header\n  header: X-Api-Key\n  how_to_obtain: Create a key at https://platform.scriptivox.com/keys. The key looks like sk_live_ followed by 48 hexadecimal characters and is\n    shown once at creation.\ndocs: https://platform.scriptivox.com/docs/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/scriptivox-com/authentication/scriptivox-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Transcription
- Audio
- Video
- Developer API
---
