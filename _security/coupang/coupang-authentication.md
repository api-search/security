---
anonymous_access: false
api_key_in: []
api_specs:
- filename: coupang-openapi-generated.yml
  format: yaml
  label: Coupang API
  slug: coupang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupang/openapi/_ae-authored/coupang-openapi-generated.yml
auth_types: []
description: Coupang uses a custom HMAC‑based authentication scheme. An OpenAPI Key (accessKey) and SecretKey are obtained from the WING site and are sent in the Authorization header using the CEA format.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Coupang Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coupang declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Coupang
provider_slug: coupang
scheme_count: 1
schemes:
- evidence: CEA algorithm={0}, access-key={1}, signed-date={2}, signature={3}
  header: Authorization
  how_to_obtain: OpenAPI Key is issued via the WING site (https://wing.coupang.com) after seller registration.
  location: header
  name: CEA
  type: hmac
slug: coupang-authentication
source_filename: coupang-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.coupang.com/ko/getting-started/old-issue-open-api-key
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.coupang.com/ko/getting-started/old-issue-open-api-key\nsources:\n- https://developers.coupang.com/ko/getting-started/old-issue-open-api-key\n- https://developers.coupang.com/ko/getting-started\n- https://developers.coupang.com/ko/getting-started/c-examples\n- https://developers.coupang.com/ko/getting-started/category-auto-matching-service-information\ndescription: Coupang uses a custom HMAC‑based authentication scheme. An OpenAPI Key (accessKey) and SecretKey are obtained from the WING site\n  and are sent in the Authorization header using the CEA format.\nschemes:\n- type: hmac\n  name: CEA\n  evidence: CEA algorithm={0}, access-key={1}, signed-date={2}, signature={3}\n  location: header\n  header: Authorization\n  how_to_obtain: OpenAPI Key is issued via the WING site (https://wing.coupang.com) after seller registration.\ndocs: https://developers.coupang.com/ko/getting-started/old-issue-open-api-key\n"
source_yaml_url: https://artifacts.apis.io/coupang/authentication/coupang-authentication.yml
summary_line: 1 scheme
tags:
- Cancellation
- E-Commerce
- South Korea
- Marketplace
- OpenAPI
- Order
- Product
- Returns
- Sellers
- Settlement
- Vendors
---
