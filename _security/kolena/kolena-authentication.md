---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kolena-client-api-openapi.yml
  format: yaml
  label: Kolena Client API
  slug: kolena-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kolena/openapi/kolena-client-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kolena Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kolena secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kolena
provider_slug: kolena
scheme_count: 1
schemes:
- description: Bearer authentication header of the form `Bearer <token>`. The `<token>` represents your API key, which must be acquired from the Kolena platform.
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/kolena-agents-openapi.yml
  - https://docs.agents.kolena.com/api-keys
  type: http
  usage:
    http_api: Set API Key as Authorization bearer token in requests
    python_client: Set API Key to `KOLENA_API_KEY` environment variable
slug: kolena-authentication
source_filename: kolena-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.agents.kolena.com/api-keys\ndocs: https://docs.agents.kolena.com/api-keys\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: Bearer authentication header of the form `Bearer <token>`. The `<token>` represents\n    your API key, which must be acquired from the Kolena platform.\n  sources:\n  - openapi/kolena-agents-openapi.yml\n  - https://docs.agents.kolena.com/api-keys\n  usage:\n    http_api: Set API Key as Authorization bearer token in requests\n    python_client: Set API Key to `KOLENA_API_KEY` environment variable\nkey_types:\n- name: Personal API Keys\n  description: All personal API Keys have the same roles and permissions as your user. Created under Profile Settings > API Keys.\n- name: Service Users and API Keys\n  plan: Enterprise\n  description: Keys not tied to a specific user's membership; creating one creates a service user with a default Organization\
  \ role that can be given per-agent permissions.\nkey_management:\n  programmatic: true\n  operations:\n  - client_create_api_key_api_v1_client_api_keys_post\n  - client_list_api_keys_api_v1_client_api_keys_get\n  - client_get_api_key_api_v1_client_api_keys__key_id__get\n  - client_delete_api_key_api_v1_client_api_keys__key_id__delete\n  expiration: Enterprise plan; org-level policies can require expiration and cap expiration periods, with email alerts before expiry.\n  last_used: The \"Last Used\" column shows when each key last authenticated a request.\noauth: false\nnote: No OAuth flows are documented for the Agents API; SSO/SCIM (e.g. Entra ID) applies to web login provisioning, not API auth.\n"
source_yaml_url: https://artifacts.apis.io/kolena/authentication/kolena-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Document Processing
- Lending
- Financial Services
- Machine Learning
---
