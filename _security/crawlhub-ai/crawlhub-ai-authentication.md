---
anonymous_access: false
api_key_in: []
api_specs:
- filename: crawlhub-ai-openapi-generated.yml
  format: yaml
  label: Crawlhub API
  slug: crawlhub-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhub-ai/openapi/_ae-authored/crawlhub-ai-openapi-generated.yml
auth_types: []
description: Crawlhub proxies (Residential, ISP, Datacenter) use HTTP Basic authentication for the proxy connection.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Crawlhub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crawlhub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Crawlhub
provider_slug: crawlhub-ai
scheme_count: 1
schemes:
- evidence: Residential proxies use username and password authentication.
  header: Proxy-Authorization
  how_to_obtain: Generate credentials (username starting with crh_ and password) in the Crawlhub dashboard under the respective proxy product and copy them into your client or environment variables.
  location: header
  name: Proxy Basic Auth
  type: http-basic
slug: crawlhub-ai-authentication
source_filename: crawlhub-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://crawlhub.ai/resources/proxy-errors/407/
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://crawlhub.ai/resources/proxy-errors/407/\nsources:\n- https://crawlhub.ai/resources/proxy-errors/407/\n- https://developers.crawlhub.ai/products/residential-proxies/authentication/\n- https://developers.crawlhub.ai/products/isp-proxies/authentication/\n- https://developers.crawlhub.ai/products/datacenter-proxies/authentication/\ndescription: Crawlhub proxies (Residential, ISP, Datacenter) use HTTP Basic authentication for the proxy connection.\nschemes:\n- type: http-basic\n  name: Proxy Basic Auth\n  evidence: Residential proxies use username and password authentication.\n  location: header\n  header: Proxy-Authorization\n  how_to_obtain: Generate credentials (username starting with crh_ and password) in the Crawlhub dashboard under the respective proxy product\n    and copy them into your client or environment variables.\nnote: The same authentication method applies to\
  \ ISP and Datacenter proxies; they also require username and password generated from the dashboard.\ndocs: https://crawlhub.ai/resources/proxy-errors/407/\n"
source_yaml_url: https://artifacts.apis.io/crawlhub-ai/authentication/crawlhub-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Proxies
- Web Scraping
---
