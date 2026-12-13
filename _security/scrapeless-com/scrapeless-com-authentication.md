---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrapeless-com-openapi-generated.yml
  format: yaml
  label: Scrapeless API
  slug: scrapeless-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeless-com/openapi/_ae-authored/scrapeless-com-openapi-generated.yml
auth_types: []
description: Scrapeless uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scrapeless Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrapeless declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scrapeless
provider_slug: scrapeless-com
scheme_count: 2
schemes:
- evidence: Your API key authenticates requests to Scrapeless.
  header: x-api-token
  how_to_obtain: Sign in to the Scrapeless dashboard, open the API key settings and copy the key.
  location: header
  name: Scrapeless API Key
  type: apiKey
- evidence: 'Scrapeless proxies use username–password authentication. Credentials and options are encoded into the --proxy-user field:'
  how_to_obtain: Obtain your channel ID and password from the Scrapeless dashboard and construct the proxy‑user string as documented.
  location: proxy-user
  name: Scrapeless Proxy Credentials
  type: apiKey
slug: scrapeless-com-authentication
source_filename: scrapeless-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scrapeless.com/en/docs/get-started/get-and-protect-your-api-key/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scrapeless.com/en/docs/get-started/get-and-protect-your-api-key/\nsources:\n- https://docs.scrapeless.com/en/docs/get-started/get-and-protect-your-api-key/\n- https://docs.scrapeless.com/en/docs/browser-crawl/agent-browser/authentication-identity/\n- https://docs.scrapeless.com/en/docs/proxies/authentication-endpoints/\n- https://docs.scrapeless.com/en/docs/developer-tools/scrapeless-mcp/authentication-transports/\ndescription: Scrapeless uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: Scrapeless API Key\n  evidence: Your API key authenticates requests to Scrapeless.\n  location: header\n  header: x-api-token\n  how_to_obtain: Sign in to the Scrapeless dashboard, open the API key settings and copy the key.\n- type: apiKey\n  name: Scrapeless Proxy Credentials\n  evidence: 'Scrapeless proxies use username–password authentication. Credentials and\
  \ options are encoded into the --proxy-user field:'\n  location: proxy-user\n  how_to_obtain: Obtain your channel ID and password from the Scrapeless dashboard and construct the proxy‑user string as documented.\nnote: No OAuth2, HTTP Bearer, or other authentication flows are documented.\ndocs: https://docs.scrapeless.com/en/docs/get-started/get-and-protect-your-api-key/\n"
source_yaml_url: https://artifacts.apis.io/scrapeless-com/authentication/scrapeless-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Web Scraping
- Automation
- Cloud Browser
- Data Infrastructure
---
