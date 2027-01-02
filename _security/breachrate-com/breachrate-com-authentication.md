---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openapi.json
  format: json
  label: BreachRate Public API
  slug: breachrate-public-api
  spec_type: OpenAPI
  url: https://breachrate.com/openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: BreachRate Authentication
name_suffix: Authentication
oauth_flows: []
overview: BreachRate declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: BreachRate
provider_slug: breachrate-com
scheme_count: 0
schemes: []
slug: breachrate-com-authentication
source_filename: breachrate-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/breachrate-com-openapi.json\nschemes: []\nsummary: >-\n  The BreachRate Public API OpenAPI 3.1 contract declares no securitySchemes\n  and no security requirements on any of its three published operations\n  (/api/scan, /api/compare, /badge/{domain}.svg). The scan, compare, and badge\n  endpoints are consumed anonymously from the hosted tools and embed snippets.\nposture: anonymous\nauth_required: false\nnotes: >-\n  Paid subscription management runs through Polar.sh as Merchant of Record and\n  is governed by the customer's Polar session rather than a BreachRate API\n  credential. Domain owners opt a domain out of scanning by calling\n  /api/opt-out (POST), which the privacy page describes as a self-service\n  action — no API key or bearer token is documented for it.\n"
source_yaml_url: https://artifacts.apis.io/breachrate-com/authentication/breachrate-com-authentication.yml
summary_line: 0 schemes
tags:
- Security Rating
- Breach Readiness
- External Exposure
- Cyber Insurance
- TLS
- DMARC
- DNS Security
- Common Crawl
- Attack Surface
---
