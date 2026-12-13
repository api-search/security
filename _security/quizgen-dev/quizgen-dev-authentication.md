---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quizgen-dev-account-api-openapi.yml
  format: yaml
  label: QuizGen Account API
  slug: quizgen-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-account-api-openapi.yml
- filename: quizgen-dev-delivery-api-openapi.yml
  format: yaml
  label: QuizGen Delivery API
  slug: quizgen-dev-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-delivery-api-openapi.yml
- filename: quizgen-dev-quizzes-api-openapi.yml
  format: yaml
  label: QuizGen Quizzes API
  slug: quizgen-dev-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-quizzes-api-openapi.yml
- filename: quizgen-dev-responses-api-openapi.yml
  format: yaml
  label: QuizGen Responses API
  slug: quizgen-dev-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-responses-api-openapi.yml
- filename: quizgen-dev-webhooks-api-openapi.yml
  format: yaml
  label: QuizGen Webhooks API
  slug: quizgen-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quizgen-dev/openapi/quizgen-dev-webhooks-api-openapi.yml
auth_types: []
description: API key issued from the dashboard (qg_live_...) or a QuizGen OAuth access token (issued when an MCP client authorizes via https://quizgen.dev/mcp).
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QuizGen Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuizGen declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: QuizGen
provider_slug: quizgen-dev
scheme_count: 1
schemes:
- evidence: API key issued from the dashboard (qg_live_...) or a QuizGen OAuth access token (issued when an MCP client authorizes via https://quizgen.dev/mcp).
  header: Authorization
  how_to_obtain: API key issued from the dashboard (qg_live_...) or OAuth via browser at https://quizgen.dev/mcp
  location: header
  name: Bearer Token
  type: http-bearer
slug: quizgen-dev-authentication
source_filename: quizgen-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://quizgen.dev/docs#tag/account/GET/me
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://quizgen.dev/docs#tag/account/GET/me\nsources:\n- https://quizgen.dev/docs#tag/account/GET/me\n- https://quizgen.dev/mcp\ndescription: API key issued from the dashboard (qg_live_...) or a QuizGen OAuth access token (issued when an MCP client authorizes via https://quizgen.dev/mcp).\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: API key issued from the dashboard (qg_live_...) or a QuizGen OAuth access token (issued when an MCP client authorizes via https://quizgen.dev/mcp).\n  location: header\n  header: Authorization\n  how_to_obtain: API key issued from the dashboard (qg_live_...) or OAuth via browser at https://quizgen.dev/mcp\ndocs: https://quizgen.dev/docs#tag/account/GET/me\n"
source_yaml_url: https://artifacts.apis.io/quizgen-dev/authentication/quizgen-dev-authentication.yml
summary_line: 1 scheme
tags:
- AI quiz generator
- Form Builder
- Lead Qualification
- event signups
- Payment Forms
- Customer Feedback
---
