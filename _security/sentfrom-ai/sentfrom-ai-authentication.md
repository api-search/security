---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sentfrom-ai-account-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Account API
  slug: sentfrom-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-account-api-openapi.yml
- filename: sentfrom-ai-attachments-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Attachments API
  slug: sentfrom-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-attachments-api-openapi.yml
- filename: sentfrom-ai-domains-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Domains API
  slug: sentfrom-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-domains-api-openapi.yml
- filename: sentfrom-ai-drafts-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Drafts API
  slug: sentfrom-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-drafts-api-openapi.yml
- filename: sentfrom-ai-inboxes-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Inboxes API
  slug: sentfrom-ai-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-inboxes-api-openapi.yml
- filename: sentfrom-ai-labels-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Labels API
  slug: sentfrom-ai-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-labels-api-openapi.yml
- filename: sentfrom-ai-lists-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Lists API
  slug: sentfrom-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-lists-api-openapi.yml
- filename: sentfrom-ai-messages-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Messages API
  slug: sentfrom-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-messages-api-openapi.yml
- filename: sentfrom-ai-threads-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Threads API
  slug: sentfrom-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-threads-api-openapi.yml
- filename: sentfrom-ai-webhooks-api-openapi.yml
  format: yaml
  label: Brightboard AI Ltd Webhooks API
  slug: sentfrom-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentfrom-ai/openapi/sentfrom-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods as published on SentFromAI documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Brightboard AI Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Brightboard AI Ltd declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Brightboard AI Ltd
provider_slug: sentfrom-ai
scheme_count: 1
schemes:
- evidence: SentFromAI authenticates with a **Bearer API key**.
  header: Authorization
  how_to_obtain: Create and revoke keys from the dashboard under **API keys**. Keys look like `sf_live_…`.
  location: header
  name: Bearer API key
  type: http-bearer
slug: sentfrom-ai-authentication
source_filename: sentfrom-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sentfrom.ai/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sentfrom.ai/authentication.md\nsources:\n- https://docs.sentfrom.ai/authentication.md\n- https://docs.sentfrom.ai/quickstart.md\n- https://docs.sentfrom.ai/agent-login/onboarding.md\ndescription: Authentication methods as published on SentFromAI documentation.\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: SentFromAI authenticates with a **Bearer API key**.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys from the dashboard under **API keys**. Keys look like `sf_live_…`.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://docs.sentfrom.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/sentfrom-ai/authentication/sentfrom-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Artificial Intelligence
- Infrastructure
- Messaging
---
