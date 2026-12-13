---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reviewflowz-com-account-api-openapi.yml
  format: yaml
  label: ReviewFlowz Account API
  slug: reviewflowz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-account-api-openapi.yml
- filename: reviewflowz-com-alerts-api-openapi.yml
  format: yaml
  label: ReviewFlowz Alerts API
  slug: reviewflowz-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-alerts-api-openapi.yml
- filename: reviewflowz-com-analytics-api-openapi.yml
  format: yaml
  label: ReviewFlowz Analytics API
  slug: reviewflowz-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-analytics-api-openapi.yml
- filename: reviewflowz-com-dimensions-api-openapi.yml
  format: yaml
  label: ReviewFlowz Dimensions API
  slug: reviewflowz-com-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-dimensions-api-openapi.yml
- filename: reviewflowz-com-organize-api-openapi.yml
  format: yaml
  label: ReviewFlowz Organize API
  slug: reviewflowz-com-organize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-organize-api-openapi.yml
- filename: reviewflowz-com-ratings-api-openapi.yml
  format: yaml
  label: ReviewFlowz Ratings API
  slug: reviewflowz-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-ratings-api-openapi.yml
- filename: reviewflowz-com-replies-api-openapi.yml
  format: yaml
  label: ReviewFlowz Replies API
  slug: reviewflowz-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-replies-api-openapi.yml
- filename: reviewflowz-com-review-requests-api-openapi.yml
  format: yaml
  label: ReviewFlowz Review requests API
  slug: reviewflowz-com-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-review-requests-api-openapi.yml
- filename: reviewflowz-com-reviews-api-openapi.yml
  format: yaml
  label: ReviewFlowz Reviews API
  slug: reviewflowz-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-reviews-api-openapi.yml
- filename: reviewflowz-com-sources-api-openapi.yml
  format: yaml
  label: ReviewFlowz Sources API
  slug: reviewflowz-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-sources-api-openapi.yml
- filename: reviewflowz-com-tools-api-openapi.yml
  format: yaml
  label: ReviewFlowz Tools API
  slug: reviewflowz-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-tools-api-openapi.yml
- filename: reviewflowz-com-webhooks-api-openapi.yml
  format: yaml
  label: ReviewFlowz Webhooks API
  slug: reviewflowz-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-webhooks-api-openapi.yml
- filename: reviewflowz-com-widgets-api-openapi.yml
  format: yaml
  label: ReviewFlowz Widgets API
  slug: reviewflowz-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-widgets-api-openapi.yml
auth_types: []
description: Authentication methods for ReviewFlowz API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ReviewFlowz Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReviewFlowz declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ReviewFlowz
provider_slug: reviewflowz-com
scheme_count: 2
schemes:
- evidence: 'Send your key on every request: Authorization: Bearer rfz_live_...'
  header: Authorization
  how_to_obtain: Create keys in Settings → API. The key is shown once after creation.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://app.reviewflowz.com/oauth/authorize
  evidence: 'It''s standard OAuth 2: the authorization code flow with PKCE.'
  how_to_obtain: Register your app via https://app.reviewflowz.com/oauth/register to receive a client_id (and client_secret if applicable). Then follow the authorization code flow with PKCE to obtain an access token.
  name: OAuth for apps
  scopes:
  - sources:read
  - reviews:read
  token_url: https://app.reviewflowz.com/oauth/token
  type: oauth2
slug: reviewflowz-com-authentication
source_filename: reviewflowz-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.reviewflowz.com/v3/docs/guides/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.reviewflowz.com/v3/docs/guides/authentication\nsources:\n- https://api.reviewflowz.com/v3/docs/guides/authentication\n- https://api.reviewflowz.com/v3/docs/guides/oauth\n- https://api.reviewflowz.com/v3/docs/guides/quickstart\n- https://help.reviewflowz.com/en/articles/13128250-getting-started-with-reviewflowz\ndescription: Authentication methods for ReviewFlowz API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send your key on every request: Authorization: Bearer rfz_live_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in Settings → API. The key is shown once after creation.\n- type: oauth2\n  name: OAuth for apps\n  evidence: 'It''s standard OAuth 2: the authorization code flow with PKCE.'\n  token_url: https://app.reviewflowz.com/oauth/token\n  authorize_url: https://app.reviewflowz.com/oauth/authorize\n  scopes:\n \
  \ - sources:read\n  - reviews:read\n  how_to_obtain: Register your app via https://app.reviewflowz.com/oauth/register to receive a client_id (and client_secret if applicable). Then\n    follow the authorization code flow with PKCE to obtain an access token.\ndocs: https://api.reviewflowz.com/v3/docs/guides/authentication\n"
source_yaml_url: https://artifacts.apis.io/reviewflowz-com/authentication/reviewflowz-com-authentication.yml
summary_line: 2 schemes
tags:
- Review Management
- AI Replies
- Integration
- Software-as-a-Service
- Multi‑Industry
---
