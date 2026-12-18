---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dart-agent-api-openapi.yml
  format: yaml
  label: Dart Agent API
  slug: dart-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-agent-api-openapi.yml
- filename: dart-attachment-api-openapi.yml
  format: yaml
  label: Dart Attachment API
  slug: dart-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-attachment-api-openapi.yml
- filename: dart-auth-api-openapi.yml
  format: yaml
  label: Dart Auth API
  slug: dart-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-auth-api-openapi.yml
- filename: dart-comment-api-openapi.yml
  format: yaml
  label: Dart Comment API
  slug: dart-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-comment-api-openapi.yml
- filename: dart-config-api-openapi.yml
  format: yaml
  label: Dart Config API
  slug: dart-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-config-api-openapi.yml
- filename: dart-dartboard-api-openapi.yml
  format: yaml
  label: Dart Dartboard API
  slug: dart-dartboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-dartboard-api-openapi.yml
- filename: dart-doc-api-openapi.yml
  format: yaml
  label: Dart Doc API
  slug: dart-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-doc-api-openapi.yml
- filename: dart-folder-api-openapi.yml
  format: yaml
  label: Dart Folder API
  slug: dart-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-folder-api-openapi.yml
- filename: dart-help-center-article-api-openapi.yml
  format: yaml
  label: Dart Help center article API
  slug: dart-help-center-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-help-center-article-api-openapi.yml
- filename: dart-skill-api-openapi.yml
  format: yaml
  label: Dart Skill API
  slug: dart-skill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-skill-api-openapi.yml
- filename: dart-task-api-openapi.yml
  format: yaml
  label: Dart Task API
  slug: dart-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-task-api-openapi.yml
- filename: dart-view-api-openapi.yml
  format: yaml
  label: Dart View API
  slug: dart-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-view-api-openapi.yml
- filename: dart-webhook-api-openapi.yml
  format: yaml
  label: Dart Webhook API
  slug: dart-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dart/openapi/dart-webhook-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dart Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Dart secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Dart
provider_slug: dart
scheme_count: 2
schemes:
- docs: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide
  dynamic_client_registration:
    endpoint: https://app.dartai.com/api/oauth/register/
    note: 'Docs: "This endpoint is public and implements RFC 7591 for OAuth 2.0 Dynamic Client Registration."'
    rfc: RFC 7591
  flows:
  - authorizationUrl: https://app.dartai.com/api/oauth/authorize/
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://app.dartai.com/api/oauth/token/
  grant_types_documented:
  - authorization_code
  - implicit
  - refresh_token
  name: oauth2
  sources:
  - openapi/dart-openapi.yml
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- description: Token-based authentication with required prefix "Bearer"
  docs: https://github.com/its-dart/dart-tools-py/blob/main/README.md
  how_to_obtain: Copy the authentication token from your Dart profile (https://app.dartai.com/?settings=account) or run `dart login` (CLI); libraries read it from the DART_TOKEN environment variable.
  name: tokenAuth
  scheme: bearer
  sources:
  - openapi/dart-openapi.yml
  type: http
slug: dart-authentication
source_filename: dart-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.dartai.com/api/oauth/authorize/\n    tokenUrl: https://app.dartai.com/api/oauth/token/\n    scopes: 2\n  sources:\n  - openapi/dart-openapi.yml\n  dynamic_client_registration:\n    rfc: RFC 7591\n    endpoint: https://app.dartai.com/api/oauth/register/\n    note: 'Docs: \"This endpoint is public and implements RFC 7591 for OAuth 2.0 Dynamic\n      Client Registration.\"'\n  grant_types_documented:\n  - authorization_code\n  - implicit\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  docs: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide\n- name: tokenAuth\n  type: http\n\
  \  scheme: bearer\n  description: Token-based authentication with required prefix \"Bearer\"\n  sources:\n  - openapi/dart-openapi.yml\n  how_to_obtain: Copy the authentication token from your Dart profile (https://app.dartai.com/?settings=account)\n    or run `dart login` (CLI); libraries read it from the DART_TOKEN environment variable.\n  docs: https://github.com/its-dart/dart-tools-py/blob/main/README.md\ndocs: https://help.dartai.com/en/articles/12618292-dart-oauth-integration-guide\nderived_from: openapi/dart-openapi.yml\nplan_requirement: 'Docs: \"Technical users on a Premium plan or above can access Dart''s\n  API, various libraries, and the CLI.\" (https://help.dartai.com/en/articles/9558290-api-libraries-and-cli)'\n"
source_yaml_url: https://artifacts.apis.io/dart/authentication/dart-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Project Management
- Artificial Intelligence
- AI Agents
- Task Management
- Productivity
- Collaboration
---
