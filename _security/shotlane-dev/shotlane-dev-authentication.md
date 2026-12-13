---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shotlane-dev-account-api-openapi.yml
  format: yaml
  label: Shotlane Account API
  slug: shotlane-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-account-api-openapi.yml
- filename: shotlane-dev-animate-api-openapi.yml
  format: yaml
  label: Shotlane Animate API
  slug: shotlane-dev-animate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-animate-api-openapi.yml
- filename: shotlane-dev-bulk-api-openapi.yml
  format: yaml
  label: Shotlane Bulk API
  slug: shotlane-dev-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-bulk-api-openapi.yml
- filename: shotlane-dev-check-api-openapi.yml
  format: yaml
  label: Shotlane Check API
  slug: shotlane-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-check-api-openapi.yml
- filename: shotlane-dev-crawl-api-openapi.yml
  format: yaml
  label: Shotlane Crawl API
  slug: shotlane-dev-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-crawl-api-openapi.yml
- filename: shotlane-dev-devices-api-openapi.yml
  format: yaml
  label: Shotlane Devices API
  slug: shotlane-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-devices-api-openapi.yml
- filename: shotlane-dev-extract-api-openapi.yml
  format: yaml
  label: Shotlane Extract API
  slug: shotlane-dev-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-extract-api-openapi.yml
- filename: shotlane-dev-map-api-openapi.yml
  format: yaml
  label: Shotlane Map API
  slug: shotlane-dev-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-map-api-openapi.yml
- filename: shotlane-dev-markdown-api-openapi.yml
  format: yaml
  label: Shotlane Markdown API
  slug: shotlane-dev-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-markdown-api-openapi.yml
- filename: shotlane-dev-monitors-api-openapi.yml
  format: yaml
  label: Shotlane Monitors API
  slug: shotlane-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-monitors-api-openapi.yml
- filename: shotlane-dev-pdf-api-openapi.yml
  format: yaml
  label: Shotlane PDF API
  slug: shotlane-dev-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-pdf-api-openapi.yml
- filename: shotlane-dev-renders-api-openapi.yml
  format: yaml
  label: Shotlane Renders API
  slug: shotlane-dev-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-renders-api-openapi.yml
- filename: shotlane-dev-report-api-openapi.yml
  format: yaml
  label: Shotlane Report API
  slug: shotlane-dev-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-report-api-openapi.yml
- filename: shotlane-dev-scrape-api-openapi.yml
  format: yaml
  label: Shotlane Scrape API
  slug: shotlane-dev-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-scrape-api-openapi.yml
- filename: shotlane-dev-screenshot-api-openapi.yml
  format: yaml
  label: Shotlane Screenshot API
  slug: shotlane-dev-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-screenshot-api-openapi.yml
- filename: shotlane-dev-screenshots-api-openapi.yml
  format: yaml
  label: Shotlane Screenshots API
  slug: shotlane-dev-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-screenshots-api-openapi.yml
- filename: shotlane-dev-signup-api-openapi.yml
  format: yaml
  label: Shotlane Signup API
  slug: shotlane-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-signup-api-openapi.yml
- filename: shotlane-dev-usage-api-openapi.yml
  format: yaml
  label: Shotlane Usage API
  slug: shotlane-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlane-dev/openapi/shotlane-dev-usage-api-openapi.yml
auth_types: []
description: Authentication schemes for Shotlane API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shotlane Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shotlane declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Shotlane
provider_slug: shotlane-dev
scheme_count: 1
schemes:
- evidence: Send it in a header, `X-API-Key` ...
  header: X-API-Key
  how_to_obtain: Created at signup or via the dashboard under API keys.
  location: header
  name: X-API-Key
  type: apiKey
slug: shotlane-dev-authentication
source_filename: shotlane-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://shotlane.dev/docs/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shotlane.dev/docs/authentication.md\nsources:\n- https://shotlane.dev/docs/authentication.md\n- https://shotlane.dev/docs/authentication\n- https://shotlane.dev/integrations\n- https://shotlane.dev/docs/mcp\ndescription: Authentication schemes for Shotlane API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Send it in a header, `X-API-Key` ...\n  location: header\n  header: X-API-Key\n  how_to_obtain: Created at signup or via the dashboard under API keys.\nnote: OAuth for MCP clients is mentioned but no token or authorize URLs, flows, or scopes are provided on the pages. 2 extracted row(s) were dropped\n  because their quote was not on the page.\ndocs: https://shotlane.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/shotlane-dev/authentication/shotlane-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Browser
- Rendering
- Automation
- Developer Tools
---
