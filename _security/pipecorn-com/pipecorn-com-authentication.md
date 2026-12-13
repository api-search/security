---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pipecorn-com-accounts-api-openapi.yml
  format: yaml
  label: Pipecorn Accounts API
  slug: pipecorn-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-accounts-api-openapi.yml
- filename: pipecorn-com-enrichments-api-openapi.yml
  format: yaml
  label: Pipecorn Enrichments API
  slug: pipecorn-com-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-enrichments-api-openapi.yml
- filename: pipecorn-com-leads-api-openapi.yml
  format: yaml
  label: Pipecorn Leads API
  slug: pipecorn-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-leads-api-openapi.yml
- filename: pipecorn-com-lists-api-openapi.yml
  format: yaml
  label: Pipecorn Lists API
  slug: pipecorn-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-lists-api-openapi.yml
- filename: pipecorn-com-miscellaneous-api-openapi.yml
  format: yaml
  label: Pipecorn Miscellaneous API
  slug: pipecorn-com-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-miscellaneous-api-openapi.yml
- filename: pipecorn-com-personas-api-openapi.yml
  format: yaml
  label: Pipecorn Personas API
  slug: pipecorn-com-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-personas-api-openapi.yml
- filename: pipecorn-com-searches-api-openapi.yml
  format: yaml
  label: Pipecorn Searches API
  slug: pipecorn-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-searches-api-openapi.yml
- filename: pipecorn-com-signals-api-openapi.yml
  format: yaml
  label: Pipecorn Signals API
  slug: pipecorn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-signals-api-openapi.yml
- filename: pipecorn-com-whats-app-api-openapi.yml
  format: yaml
  label: Pipecorn Whats App API
  slug: pipecorn-com-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-whats-app-api-openapi.yml
auth_types: []
description: Authentication schemes for Pipecorn API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pipecorn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pipecorn declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pipecorn
provider_slug: pipecorn-com
scheme_count: 2
schemes:
- evidence: Authenticate Pipecorn API requests with an API key in the X-API-KEY header.
  header: X-API-KEY
  how_to_obtain: Generate your personal API key in the Pipecorn dashboard settings at https://app.pipecorn.com/settings/apis/keys.
  location: header
  name: Personal API key
  type: apiKey
- evidence: Workspaces on the Scale plan can also create a workspace API key, sent in the X-WORKSPACE-KEY header instead.
  header: X-WORKSPACE-KEY
  how_to_obtain: Create a workspace API key in the Pipecorn dashboard (available on the Scale plan).
  location: header
  name: Workspace API key
  type: apiKey
slug: pipecorn-com-authentication
source_filename: pipecorn-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pipecorn.com/api-reference/API-key.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pipecorn.com/api-reference/API-key.md\nsources:\n- https://docs.pipecorn.com/api-reference/API-key.md\n- https://docs.pipecorn.com/essentials/authentication.md\n- https://docs.pipecorn.com/mcp/setup/claude.md\n- https://docs.pipecorn.com/mcp/setup/chatgpt.md\ndescription: Authentication schemes for Pipecorn API\nschemes:\n- type: apiKey\n  name: Personal API key\n  evidence: Authenticate Pipecorn API requests with an API key in the X-API-KEY header.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Generate your personal API key in the Pipecorn dashboard settings at https://app.pipecorn.com/settings/apis/keys.\n- type: apiKey\n  name: Workspace API key\n  evidence: Workspaces on the Scale plan can also create a workspace API key, sent in the X-WORKSPACE-KEY header instead.\n  location: header\n  header: X-WORKSPACE-KEY\n  how_to_obtain: Create a workspace API\
  \ key in the Pipecorn dashboard (available on the Scale plan).\nnote: OAuth authentication is mentioned for Claude and ChatGPT connectors, but no token or authorize URLs, scopes, or flow details are provided\n  in the documentation.\ndocs: https://docs.pipecorn.com/api-reference/API-key.md\n"
source_yaml_url: https://artifacts.apis.io/pipecorn-com/authentication/pipecorn-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- B2B
- Lead Enrichment
- Sales Automation
- Data API
---
