---
anonymous_access: false
api_key_in: []
api_specs:
- filename: browsable-app-openapi-generated.yml
  format: yaml
  label: Browsable API
  slug: browsable-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browsable-app/openapi/_ae-authored/browsable-app-openapi-generated.yml
auth_types: []
description: Authenticate API requests with a Browsable API key and use task metadata to discover live pricing and schema information.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Browsable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Browsable declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Browsable
provider_slug: browsable-app
scheme_count: 1
schemes:
- evidence: 'All API requests require a Bearer token in the Authorization header:'
  header: Authorization
  how_to_obtain: Sign up for a Browsable account at browsable.app, open the API Keys page in your dashboard, create a key and store it securely.
  location: header
  name: Bearer
  type: http-bearer
slug: browsable-app-authentication
source_filename: browsable-app-authentication.yml
source_heading: Authentication Profile
source_url: https://www.browsable.app/docs/guides/authentication/
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.browsable.app/docs/guides/authentication/\nsources:\n- https://www.browsable.app/docs/guides/authentication/\n- https://www.browsable.app/docs/api/admin/api-keys/\n- https://www.browsable.app/docs/guides/quickstart/\ndescription: Authenticate API requests with a Browsable API key and use task metadata to discover live pricing and schema information.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'All API requests require a Bearer token in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up for a Browsable account at browsable.app, open the API Keys page in your dashboard, create a key and store it securely.\ndocs: https://www.browsable.app/docs/guides/authentication/\n"
source_yaml_url: https://artifacts.apis.io/browsable-app/authentication/browsable-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Extraction
- Web Scraping
- Automation
- Marketplace
---
