---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryadlicio-com-export-api-openapi.yml
  format: yaml
  label: Adlicio Export API
  slug: tryadlicio-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryadlicio-com/openapi/tryadlicio-com-export-api-openapi.yml
auth_types: []
description: Authentication methods for Adlicio as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Adlicio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adlicio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Adlicio
provider_slug: tryadlicio-com
scheme_count: 2
schemes:
- evidence: Copy COMMENTSCRAPER_CLI_TOKEN=<token> commentscraper scrape "<url>" --quiet
  location: environment
  name: CLI token
  type: other
- authorize_url: https://mcp.tryadlicio.com/mcp
  evidence: 'Authentication: OAuth.'
  how_to_obtain: Sign in to Adlicio via the connector UI and click Allow access.
  name: Adlicio OAuth
  type: oauth2
slug: tryadlicio-com-authentication
source_filename: tryadlicio-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tryadlicio.com/docs/cli/commands
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tryadlicio.com/docs/cli/commands\nsources:\n- https://tryadlicio.com/docs/cli/commands\n- https://tryadlicio.com/mcp\n- https://tryadlicio.com/docs/quickstart\n- https://tryadlicio.com/docs/cli\ndescription: Authentication methods for Adlicio as documented\nschemes:\n- type: other\n  name: CLI token\n  evidence: Copy COMMENTSCRAPER_CLI_TOKEN=<token> commentscraper scrape \"<url>\" --quiet\n  location: environment\n- type: oauth2\n  name: Adlicio OAuth\n  evidence: 'Authentication: OAuth.'\n  authorize_url: https://mcp.tryadlicio.com/mcp\n  how_to_obtain: Sign in to Adlicio via the connector UI and click Allow access.\ndocs: https://tryadlicio.com/docs/cli/commands\n"
source_yaml_url: https://artifacts.apis.io/tryadlicio-com/authentication/tryadlicio-com-authentication.yml
summary_line: 2 schemes
tags:
- Customer Research
- E-Commerce
- Marketing
- Artificial Intelligence
- Reviews
---
