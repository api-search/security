---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for PricingArchive API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PricingArchive Authentication
name_suffix: Authentication
oauth_flows: []
overview: PricingArchive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PricingArchive
provider_slug: pricingarchive-com
scheme_count: 2
schemes:
- evidence: 'Authenticate every request with your secret key in the Authorization header: Authorization: Bearer pa_xxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: Create in dashboard under API → API Keys.
  location: header
  name: Bearer
  type: http-bearer
- evidence: The X-API-Key header is also accepted.
  header: X-API-Key
  how_to_obtain: Create in dashboard under API → API Keys.
  location: header
  name: X-API-Key
  type: apiKey
slug: pricingarchive-com-authentication
source_filename: pricingarchive-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pricingarchive.com/changes/api/docs/authentication
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pricingarchive.com/changes/api/docs/authentication\nsources:\n- https://pricingarchive.com/changes/api/docs/authentication\n- https://pricingarchive.com/changes/api/docs/api-keys\n- https://pricingarchive.com/changes/auth/login.php\n- https://pricingarchive.com/changes/auth/login.php?register=1&returnTo=user%2Fapi%2Fkeys%2F\ndescription: Authentication schemes for PricingArchive API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authenticate every request with your secret key in the Authorization header: Authorization: Bearer pa_xxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: Create in dashboard under API → API Keys.\n- type: apiKey\n  name: X-API-Key\n  evidence: The X-API-Key header is also accepted.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create in dashboard under API → API Keys.\ndocs: https://pricingarchive.com/changes/api/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/pricingarchive-com/authentication/pricingarchive-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Pricing
- Subscription
- Data
---
