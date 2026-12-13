---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: zoomin-announcements-api-openapi.yml
  format: yaml
  label: Zoomin Announcements API
  slug: zoomin-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-announcements-api-openapi.yml
- filename: zoomin-audit-api-openapi.yml
  format: yaml
  label: Zoomin Audit API
  slug: zoomin-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-audit-api-openapi.yml
- filename: zoomin-bundle-api-openapi.yml
  format: yaml
  label: Zoomin Bundle API
  slug: zoomin-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-api-openapi.yml
- filename: zoomin-bundle-list-api-openapi.yml
  format: yaml
  label: Zoomin Bundle List API
  slug: zoomin-bundle-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-list-api-openapi.yml
- filename: zoomin-categories-api-openapi.yml
  format: yaml
  label: Zoomin Categories API
  slug: zoomin-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-categories-api-openapi.yml
- filename: zoomin-content-role-group-api-openapi.yml
  format: yaml
  label: Zoomin Content Role Group API
  slug: zoomin-content-role-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-content-role-group-api-openapi.yml
- filename: zoomin-ratings-comments-votes-api-openapi.yml
  format: yaml
  label: Zoomin Ratings, comments, votes API
  slug: zoomin-ratings-comments-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-ratings-comments-votes-api-openapi.yml
- filename: zoomin-search-api-openapi.yml
  format: yaml
  label: Zoomin Search API
  slug: zoomin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-search-api-openapi.yml
- filename: zoomin-system-api-openapi.yml
  format: yaml
  label: Zoomin System API
  slug: zoomin-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-system-api-openapi.yml
- filename: zoomin-taxonomy-api-openapi.yml
  format: yaml
  label: Zoomin Taxonomy API
  slug: zoomin-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-taxonomy-api-openapi.yml
- filename: zoomin-users-api-openapi.yml
  format: yaml
  label: Zoomin Users API
  slug: zoomin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Zoomin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoomin secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zoomin
provider_slug: zoomin
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: The preferred way to [authenticate to the Zoomin API](https://docs.zoominsoftware.com/bundle/api-auth/page/zoomin_api_authentication.html) is with JSON Web Tokens (JWT).
  name: zoomin_jwt
  scheme: bearer
  sources:
  - openapi/zoomin-openapi.yml
  type: http
- description: You can [authenticate to the Zoomin API](https://docs.zoominsoftware.com/bundle/api-auth/page/zoomin_api_authentication.html) with an API access key. This method is deprecated.
  in: query
  name: user_access_key
  parameter: signature
  sources:
  - openapi/zoomin-openapi.yml
  type: apiKey
slug: zoomin-authentication
source_filename: zoomin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoomin-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: zoomin_jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: The preferred way to [authenticate to the Zoomin API](https://docs.zoominsoftware.com/bundle/api-auth/page/zoomin_api_authentication.html)\n    is with JSON Web Tokens (JWT).\n  sources:\n  - openapi/zoomin-openapi.yml\n- name: user_access_key\n  type: apiKey\n  in: query\n  parameter: signature\n  description: You can [authenticate to the Zoomin API](https://docs.zoominsoftware.com/bundle/api-auth/page/zoomin_api_authentication.html)\n    with an API access key. This method is deprecated.\n  sources:\n  - openapi/zoomin-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoomin/authentication/zoomin-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Cloud
- Content
- Documentation
- Knowledge Management
- Customer Service
- Customer Experience
- Analytics
- Salesforce
---
