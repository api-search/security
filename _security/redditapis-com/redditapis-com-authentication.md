---
anonymous_access: false
api_key_in: []
api_specs:
- filename: redditapis-com-account-api-openapi.yml
  format: yaml
  label: redditapis-com Account API
  slug: redditapis-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-account-api-openapi.yml
- filename: redditapis-com-auth-api-openapi.yml
  format: yaml
  label: redditapis-com Auth API
  slug: redditapis-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-auth-api-openapi.yml
- filename: redditapis-com-direct-messages-api-openapi.yml
  format: yaml
  label: redditapis-com Direct Messages API
  slug: redditapis-com-direct-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-direct-messages-api-openapi.yml
- filename: redditapis-com-feedback-api-openapi.yml
  format: yaml
  label: redditapis-com Feedback API
  slug: redditapis-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-feedback-api-openapi.yml
- filename: redditapis-com-listings-search-api-openapi.yml
  format: yaml
  label: redditapis-com Listings & Search API
  slug: redditapis-com-listings-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-listings-search-api-openapi.yml
- filename: redditapis-com-monitoring-api-openapi.yml
  format: yaml
  label: redditapis-com Monitoring API
  slug: redditapis-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-monitoring-api-openapi.yml
- filename: redditapis-com-posts-api-openapi.yml
  format: yaml
  label: redditapis-com Posts API
  slug: redditapis-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-posts-api-openapi.yml
- filename: redditapis-com-profile-api-openapi.yml
  format: yaml
  label: redditapis-com Profile API
  slug: redditapis-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-profile-api-openapi.yml
- filename: redditapis-com-users-api-openapi.yml
  format: yaml
  label: redditapis-com Users API
  slug: redditapis-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-users-api-openapi.yml
- filename: redditapis-com-write-api-openapi.yml
  format: yaml
  label: redditapis-com Write API
  slug: redditapis-com-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redditapis-com/openapi/redditapis-com-write-api-openapi.yml
auth_types: []
description: Redditapis uses a simple API key that is sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: redditapis-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: redditapis-com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: redditapis-com
provider_slug: redditapis-com
scheme_count: 1
schemes:
- evidence: Sign up for a Redditapis key, then send a GET request to api.redditapis.com with an Authorization header set to Bearer YOUR_API_KEY.
  header: Authorization
  how_to_obtain: Sign up at redditapis.com; the bearer token is issued immediately and can be copied from the dashboard.
  location: header
  name: API Key
  type: http-bearer
slug: redditapis-com-authentication
source_filename: redditapis-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.redditapis.com/reddit-api-key
source_yaml: "generated: '2026-10-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.redditapis.com/reddit-api-key\nsources:\n- https://www.redditapis.com/reddit-api-key\n- https://www.redditapis.com/quickstart\ndescription: Redditapis uses a simple API key that is sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Sign up for a Redditapis key, then send a GET request to api.redditapis.com with an Authorization header set to Bearer YOUR_API_KEY.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up at redditapis.com; the bearer token is issued immediately and can be copied from the dashboard.\nnote: No OAuth2 flows or other authentication schemes are described on the referenced pages.\ndocs: https://www.redditapis.com/reddit-api-key\n"
source_yaml_url: https://artifacts.apis.io/redditapis-com/authentication/redditapis-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Reddit
- Pay-per-call
- Artificial Intelligence
---
