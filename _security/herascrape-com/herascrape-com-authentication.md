---
anonymous_access: false
api_key_in: []
api_specs:
- filename: herascrape-com-public-api-openapi.yml
  format: yaml
  label: herascrape Public API
  slug: herascrape-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/herascrape-com/openapi/herascrape-com-public-api-openapi.yml
auth_types: []
description: Authentication schemes for herascrape
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: herascrape Authentication
name_suffix: Authentication
oauth_flows: []
overview: herascrape declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: herascrape
provider_slug: herascrape-com
scheme_count: 1
schemes:
- evidence: 'Every request carries your key in the X-Api-Key header:'
  header: X-Api-Key
  how_to_obtain: Create a key in the dashboard (plaintext shown once at creation).
  location: header
  name: X-Api-Key
  type: apiKey
slug: herascrape-com-authentication
source_filename: herascrape-com-authentication.yml
source_heading: Authentication Profile
source_url: https://herascrape.com/docs/getting-started/authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://herascrape.com/docs/getting-started/authentication\nsources:\n- https://herascrape.com/docs/getting-started/authentication\n- https://herascrape.com/docs/getting-started/quickstart\n- https://herascrape.com/docs/getting-started/pricing\n- https://herascrape.com/docs/getting-started/errors\ndescription: Authentication schemes for herascrape\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'Every request carries your key in the X-Api-Key header:'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a key in the dashboard (plaintext shown once at creation).\nnote: No OAuth2, http-bearer, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://herascrape.com/docs/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/herascrape-com/authentication/herascrape-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Instagram
- Web Scraping
- Data
---
