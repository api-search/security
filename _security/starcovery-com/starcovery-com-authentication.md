---
anonymous_access: false
api_key_in: []
api_specs:
- filename: starcovery-com-billing-api-openapi.yml
  format: yaml
  label: Starcovery Billing API
  slug: starcovery-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-billing-api-openapi.yml
- filename: starcovery-com-campaigns-api-openapi.yml
  format: yaml
  label: Starcovery Campaigns API
  slug: starcovery-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-campaigns-api-openapi.yml
- filename: starcovery-com-contact-api-openapi.yml
  format: yaml
  label: Starcovery Contact API
  slug: starcovery-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-contact-api-openapi.yml
- filename: starcovery-com-feedback-api-openapi.yml
  format: yaml
  label: Starcovery Feedback API
  slug: starcovery-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-feedback-api-openapi.yml
- filename: starcovery-com-health-api-openapi.yml
  format: yaml
  label: Starcovery Health API
  slug: starcovery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-health-api-openapi.yml
- filename: starcovery-com-keys-api-openapi.yml
  format: yaml
  label: Starcovery Keys API
  slug: starcovery-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-keys-api-openapi.yml
- filename: starcovery-com-profileclaims-api-openapi.yml
  format: yaml
  label: Starcovery Profile Claims API
  slug: starcovery-com-profileclaims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-profileclaims-api-openapi.yml
- filename: starcovery-com-search-api-openapi.yml
  format: yaml
  label: Starcovery Search API
  slug: starcovery-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-search-api-openapi.yml
- filename: starcovery-com-threads-api-openapi.yml
  format: yaml
  label: Starcovery Threads API
  slug: starcovery-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-threads-api-openapi.yml
- filename: starcovery-com-tools-api-openapi.yml
  format: yaml
  label: Starcovery Tools API
  slug: starcovery-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-tools-api-openapi.yml
- filename: starcovery-com-videos-api-openapi.yml
  format: yaml
  label: Starcovery Videos API
  slug: starcovery-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-videos-api-openapi.yml
- filename: starcovery-com-whoami-api-openapi.yml
  format: yaml
  label: Starcovery Whoami API
  slug: starcovery-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-whoami-api-openapi.yml
auth_types: []
description: Authentication methods for Starcovery API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Starcovery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Starcovery declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Starcovery
provider_slug: starcovery-com
scheme_count: 2
schemes:
- evidence: 'The x-api-key header accepts a Settings API key, and is read only when Authorization carries no Bearer credential: a request with both headers is answered by Authorization alone.'
  header: x-api-key
  how_to_obtain: An organization admin creates a Settings API key in Settings > API Keys.
  location: header
  name: Settings API key
  type: apiKey
- evidence: OAuth access token. An MCP host that supports OAuth signs in when prompted.
  header: Authorization
  how_to_obtain: A person signs in through Starcovery login or the OAuth flow of an MCP client, receiving an access token from Clerk.
  location: header
  name: OAuth access token
  type: http-bearer
slug: starcovery-com-authentication
source_filename: starcovery-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.starcovery.com/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.starcovery.com/docs/authentication\nsources:\n- https://www.starcovery.com/docs/authentication\n- https://www.starcovery.com/docs/quickstart\ndescription: Authentication methods for Starcovery API\nschemes:\n- type: apiKey\n  name: Settings API key\n  evidence: 'The x-api-key header accepts a Settings API key, and is read only when Authorization carries no Bearer credential: a request with\n    both headers is answered by Authorization alone.'\n  location: header\n  header: x-api-key\n  how_to_obtain: An organization admin creates a Settings API key in Settings > API Keys.\n- type: http-bearer\n  name: OAuth access token\n  evidence: OAuth access token. An MCP host that supports OAuth signs in when prompted.\n  location: header\n  header: Authorization\n  how_to_obtain: A person signs in through Starcovery login or the OAuth flow of an MCP client, receiving an access\
  \ token from Clerk.\ndocs: https://www.starcovery.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/starcovery-com/authentication/starcovery-com-authentication.yml
summary_line: 2 schemes
tags:
- Marketing
- Influencer
- Creator Economy
- Social Media
- Software-as-a-Service
---
