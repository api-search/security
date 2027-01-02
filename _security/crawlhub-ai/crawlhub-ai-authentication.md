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
description: The Web Scraping API and SERP API use HTTP Basic authentication with an API username and password. The proxies use a separate username and password. Neither is the dashboard sign-in.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Crawlhub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crawlhub declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Crawlhub
provider_slug: crawlhub-ai
scheme_count: 2
schemes:
- applies_to:
  - Web Scraping API
  - SERP API
  evidence: HTTP Basic with your API username and password
  header: Authorization
  how_to_obtain: Generate credentials on the API product page in the dashboard.
  location: header
  name: API credentials
  scheme: basic
  type: http
- applies_to:
  - Residential proxies
  - ISP proxies
  - Datacenter proxies
  evidence: Residential proxies use username and password authentication.
  header: Proxy-Authorization
  how_to_obtain: Generate credentials on the proxy product page in the dashboard. The username starts with crh_.
  location: header
  name: Proxy credentials
  scheme: basic
  type: http
slug: crawlhub-ai-authentication
source_filename: crawlhub-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.crawlhub.ai/products/web-scraping-api/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.crawlhub.ai/products/web-scraping-api/\nsources:\n- https://developers.crawlhub.ai/products/web-scraping-api/\n- https://developers.crawlhub.ai/products/serp-api/\n- https://developers.crawlhub.ai/products/residential-proxies/authentication/\n- https://developers.crawlhub.ai/products/isp-proxies/authentication/\n- https://developers.crawlhub.ai/products/datacenter-proxies/authentication/\n- https://developers.crawlhub.ai/getting-started/account/\ndescription: The Web Scraping API and SERP API use HTTP Basic authentication with an API username and password. The proxies use a separate username\n  and password. Neither is the dashboard sign-in.\nschemes:\n- type: http\n  scheme: basic\n  name: API credentials\n  applies_to:\n  - Web Scraping API\n  - SERP API\n  location: header\n  header: Authorization\n  evidence: HTTP Basic with your API username and password\n  how_to_obtain: Generate credentials on the\
  \ API product page in the dashboard.\n- type: http\n  scheme: basic\n  name: Proxy credentials\n  applies_to:\n  - Residential proxies\n  - ISP proxies\n  - Datacenter proxies\n  location: header\n  header: Proxy-Authorization\n  evidence: Residential proxies use username and password authentication.\n  how_to_obtain: Generate credentials on the proxy product page in the dashboard. The username starts with crh_.\ndocs: https://developers.crawlhub.ai/products/web-scraping-api/\n"
source_yaml_url: https://artifacts.apis.io/crawlhub-ai/authentication/crawlhub-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data
- Proxies
- Web Scraping
- Search
- SERP
---
