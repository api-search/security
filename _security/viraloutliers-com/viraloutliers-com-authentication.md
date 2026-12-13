---
anonymous_access: false
api_key_in: []
api_specs:
- filename: viraloutliers-com-alerts-api-openapi.yml
  format: yaml
  label: Viral Outliers Alerts API
  slug: viraloutliers-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-alerts-api-openapi.yml
- filename: viraloutliers-com-categories-api-openapi.yml
  format: yaml
  label: Viral Outliers Categories API
  slug: viraloutliers-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-categories-api-openapi.yml
- filename: viraloutliers-com-crawls-api-openapi.yml
  format: yaml
  label: Viral Outliers Crawls API
  slug: viraloutliers-com-crawls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-crawls-api-openapi.yml
- filename: viraloutliers-com-credits-api-openapi.yml
  format: yaml
  label: Viral Outliers Credits API
  slug: viraloutliers-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-credits-api-openapi.yml
- filename: viraloutliers-com-feedback-api-openapi.yml
  format: yaml
  label: Viral Outliers Feedback API
  slug: viraloutliers-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-feedback-api-openapi.yml
- filename: viraloutliers-com-jobs-api-openapi.yml
  format: yaml
  label: Viral Outliers Jobs API
  slug: viraloutliers-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-jobs-api-openapi.yml
- filename: viraloutliers-com-posts-api-openapi.yml
  format: yaml
  label: Viral Outliers Posts API
  slug: viraloutliers-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-posts-api-openapi.yml
- filename: viraloutliers-com-pricing-api-openapi.yml
  format: yaml
  label: Viral Outliers Pricing API
  slug: viraloutliers-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-pricing-api-openapi.yml
- filename: viraloutliers-com-profiles-api-openapi.yml
  format: yaml
  label: Viral Outliers Profiles API
  slug: viraloutliers-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-profiles-api-openapi.yml
- filename: viraloutliers-com-projects-api-openapi.yml
  format: yaml
  label: Viral Outliers Projects API
  slug: viraloutliers-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-projects-api-openapi.yml
- filename: viraloutliers-com-remixes-api-openapi.yml
  format: yaml
  label: Viral Outliers Remixes API
  slug: viraloutliers-com-remixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-remixes-api-openapi.yml
- filename: viraloutliers-com-search-api-openapi.yml
  format: yaml
  label: Viral Outliers Search API
  slug: viraloutliers-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-search-api-openapi.yml
- filename: viraloutliers-com-tracking-api-openapi.yml
  format: yaml
  label: Viral Outliers Tracking API
  slug: viraloutliers-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-tracking-api-openapi.yml
- filename: viraloutliers-com-transcriptions-api-openapi.yml
  format: yaml
  label: Viral Outliers Transcriptions API
  slug: viraloutliers-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-transcriptions-api-openapi.yml
- filename: viraloutliers-com-trending-api-openapi.yml
  format: yaml
  label: Viral Outliers Trending API
  slug: viraloutliers-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-trending-api-openapi.yml
- filename: viraloutliers-com-trends-api-openapi.yml
  format: yaml
  label: Viral Outliers Trends API
  slug: viraloutliers-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-trends-api-openapi.yml
- filename: viraloutliers-com-visual-analysis-api-openapi.yml
  format: yaml
  label: Viral Outliers Visual Analysis API
  slug: viraloutliers-com-visual-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-visual-analysis-api-openapi.yml
- filename: viraloutliers-com-watchlists-api-openapi.yml
  format: yaml
  label: Viral Outliers Watchlists API
  slug: viraloutliers-com-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viraloutliers-com/openapi/viraloutliers-com-watchlists-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Viral Outliers Authentication
name_suffix: Authentication
oauth_flows: []
overview: Viral Outliers declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Viral Outliers
provider_slug: viraloutliers-com
scheme_count: 2
schemes:
- evidence: 'curl -X POST https://viraloutliers.com/api/v1/search/content \ -H "Authorization: Bearer so_live_YOUR_KEY" \'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API Keys; the key starts with so_live_ and is used as the Bearer token.
  location: header
  name: Bearer token
  type: http-bearer
- authorize_url: https://viraloutliers.com/api/mcp/oauth
  evidence: sign in with your Viral Outliers account (OAuth, nothing to copy) on https://viraloutliers.com/api/mcp/oauth
  how_to_obtain: Use the OAuth sign‑in URL to authenticate via the Viral Outliers account; no client credentials are required.
  name: OAuth sign‑in
  type: oauth2
slug: viraloutliers-com-authentication
source_filename: viraloutliers-com-authentication.yml
source_heading: Authentication Profile
source_url: https://viraloutliers.com/docs/getting-started
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://viraloutliers.com/docs/getting-started\nsources:\n- https://viraloutliers.com/docs/getting-started\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'curl -X POST https://viraloutliers.com/api/v1/search/content \\ -H \"Authorization: Bearer so_live_YOUR_KEY\" \\'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API Keys; the key starts with so_live_ and is used as the Bearer token.\n- type: oauth2\n  name: OAuth sign‑in\n  evidence: sign in with your Viral Outliers account (OAuth, nothing to copy) on https://viraloutliers.com/api/mcp/oauth\n  authorize_url: https://viraloutliers.com/api/mcp/oauth\n  how_to_obtain: Use the OAuth sign‑in URL to authenticate via the Viral Outliers account; no client credentials are required.\ndocs: https://viraloutliers.com/docs/getting-started\n"
source_yaml_url: https://artifacts.apis.io/viraloutliers-com/authentication/viraloutliers-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Analytics
- Content Generation
---
