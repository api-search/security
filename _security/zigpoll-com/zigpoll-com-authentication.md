---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zigpoll-com-account-api-openapi.yml
  format: yaml
  label: Zigpoll Account API
  slug: zigpoll-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-account-api-openapi.yml
- filename: zigpoll-com-accounts-api-openapi.yml
  format: yaml
  label: Zigpoll Accounts API
  slug: zigpoll-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-accounts-api-openapi.yml
- filename: zigpoll-com-commit-api-openapi.yml
  format: yaml
  label: Zigpoll Commit API
  slug: zigpoll-com-commit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-commit-api-openapi.yml
- filename: zigpoll-com-emails-api-openapi.yml
  format: yaml
  label: Zigpoll Emails API
  slug: zigpoll-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-emails-api-openapi.yml
- filename: zigpoll-com-generate-survey-link-api-openapi.yml
  format: yaml
  label: Zigpoll Generate Survey Link API
  slug: zigpoll-com-generate-survey-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-generate-survey-link-api-openapi.yml
- filename: zigpoll-com-insights-api-openapi.yml
  format: yaml
  label: Zigpoll Insights API
  slug: zigpoll-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-insights-api-openapi.yml
- filename: zigpoll-com-me-api-openapi.yml
  format: yaml
  label: Zigpoll Me API
  slug: zigpoll-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-me-api-openapi.yml
- filename: zigpoll-com-participants-api-openapi.yml
  format: yaml
  label: Zigpoll Participants API
  slug: zigpoll-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-participants-api-openapi.yml
- filename: zigpoll-com-poll-api-openapi.yml
  format: yaml
  label: Zigpoll Poll API
  slug: zigpoll-com-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-poll-api-openapi.yml
- filename: zigpoll-com-polls-api-openapi.yml
  format: yaml
  label: Zigpoll Polls API
  slug: zigpoll-com-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-polls-api-openapi.yml
- filename: zigpoll-com-research-api-openapi.yml
  format: yaml
  label: Zigpoll Research API
  slug: zigpoll-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-research-api-openapi.yml
- filename: zigpoll-com-responses-api-openapi.yml
  format: yaml
  label: Zigpoll Responses API
  slug: zigpoll-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-responses-api-openapi.yml
- filename: zigpoll-com-send-email-api-openapi.yml
  format: yaml
  label: Zigpoll Send Email API
  slug: zigpoll-com-send-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-email-api-openapi.yml
- filename: zigpoll-com-send-sms-api-openapi.yml
  format: yaml
  label: Zigpoll Send Sms API
  slug: zigpoll-com-send-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-send-sms-api-openapi.yml
- filename: zigpoll-com-slide-api-openapi.yml
  format: yaml
  label: Zigpoll Slide API
  slug: zigpoll-com-slide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slide-api-openapi.yml
- filename: zigpoll-com-slides-api-openapi.yml
  format: yaml
  label: Zigpoll Slides API
  slug: zigpoll-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-slides-api-openapi.yml
- filename: zigpoll-com-webhooks-api-openapi.yml
  format: yaml
  label: Zigpoll Webhooks API
  slug: zigpoll-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zigpoll-com/openapi/zigpoll-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zigpoll Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zigpoll declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zigpoll
provider_slug: zigpoll-com
scheme_count: 1
schemes:
- evidence: Copy your API key. For every request you make, add a header with name equal to Authentication and value equal to YOUR API KEY.
  header: Authentication
  how_to_obtain: Log into the Zigpoll Dashboard → Click Integrations → Scroll down to Private Keys → click Add Key → Give the key a label, copy the key for use with the API.
  location: header
  name: API Key
  type: apiKey
slug: zigpoll-com-authentication
source_filename: zigpoll-com-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.zigpoll.com/reference/authentication-1.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.zigpoll.com/reference/authentication-1.md\nsources:\n- https://apidocs.zigpoll.com/reference/authentication-1.md\n- https://apidocs.zigpoll.com/reference/authentication-1\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Copy your API key. For every request you make, add a header with name equal to Authentication and value equal to YOUR API KEY.\n  location: header\n  header: Authentication\n  how_to_obtain: Log into the Zigpoll Dashboard → Click Integrations → Scroll down to Private Keys → click Add Key → Give the key a label, copy\n    the key for use with the API.\ndocs: https://apidocs.zigpoll.com/reference/authentication-1.md\n"
source_yaml_url: https://artifacts.apis.io/zigpoll-com/authentication/zigpoll-com-authentication.yml
summary_line: 1 scheme
tags:
- Surveys
- E-Commerce
- Shopify
- Customer Feedback
- Analytics
---
