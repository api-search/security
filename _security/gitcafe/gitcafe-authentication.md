---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: gitcafe-actions-api-openapi.yml
  format: yaml
  label: GitCafe Actions API
  slug: gitcafe-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-actions-api-openapi.yml
- filename: gitcafe-administration-api-openapi.yml
  format: yaml
  label: GitCafe Administration API
  slug: gitcafe-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-administration-api-openapi.yml
- filename: gitcafe-apps-api-openapi.yml
  format: yaml
  label: GitCafe Apps API
  slug: gitcafe-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-apps-api-openapi.yml
- filename: gitcafe-attachments-api-openapi.yml
  format: yaml
  label: GitCafe Attachments API
  slug: gitcafe-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-attachments-api-openapi.yml
- filename: gitcafe-authentication-api-openapi.yml
  format: yaml
  label: GitCafe Authentication API
  slug: gitcafe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-authentication-api-openapi.yml
- filename: gitcafe-avatars-api-openapi.yml
  format: yaml
  label: GitCafe Avatars API
  slug: gitcafe-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-avatars-api-openapi.yml
- filename: gitcafe-billing-api-openapi.yml
  format: yaml
  label: GitCafe Billing API
  slug: gitcafe-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-billing-api-openapi.yml
- filename: gitcafe-ci-api-openapi.yml
  format: yaml
  label: GitCafe CI API
  slug: gitcafe-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-ci-api-openapi.yml
- filename: gitcafe-comments-api-openapi.yml
  format: yaml
  label: GitCafe Comments API
  slug: gitcafe-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-comments-api-openapi.yml
- filename: gitcafe-credentials-api-openapi.yml
  format: yaml
  label: GitCafe Credentials API
  slug: gitcafe-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-credentials-api-openapi.yml
- filename: gitcafe-feedback-api-openapi.yml
  format: yaml
  label: GitCafe Feedback API
  slug: gitcafe-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-feedback-api-openapi.yml
- filename: gitcafe-git-mirrors-api-openapi.yml
  format: yaml
  label: GitCafe Git mirrors API
  slug: gitcafe-git-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-git-mirrors-api-openapi.yml
- filename: gitcafe-github-api-openapi.yml
  format: yaml
  label: GitCafe GitHub API
  slug: gitcafe-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-github-api-openapi.yml
- filename: gitcafe-issues-api-openapi.yml
  format: yaml
  label: GitCafe Issues API
  slug: gitcafe-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-issues-api-openapi.yml
- filename: gitcafe-oauth-api-openapi.yml
  format: yaml
  label: GitCafe OAuth API
  slug: gitcafe-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-oauth-api-openapi.yml
- filename: gitcafe-organizations-api-openapi.yml
  format: yaml
  label: GitCafe Organizations API
  slug: gitcafe-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-organizations-api-openapi.yml
- filename: gitcafe-pull-requests-api-openapi.yml
  format: yaml
  label: GitCafe Pull Requests API
  slug: gitcafe-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-pull-requests-api-openapi.yml
- filename: gitcafe-repositories-api-openapi.yml
  format: yaml
  label: GitCafe Repositories API
  slug: gitcafe-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repositories-api-openapi.yml
- filename: gitcafe-repository-emojis-api-openapi.yml
  format: yaml
  label: GitCafe Repository emojis API
  slug: gitcafe-repository-emojis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repository-emojis-api-openapi.yml
- filename: gitcafe-repository-source-api-openapi.yml
  format: yaml
  label: GitCafe Repository source API
  slug: gitcafe-repository-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repository-source-api-openapi.yml
- filename: gitcafe-teams-api-openapi.yml
  format: yaml
  label: GitCafe Teams API
  slug: gitcafe-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-teams-api-openapi.yml
- filename: gitcafe-users-api-openapi.yml
  format: yaml
  label: GitCafe Users API
  slug: gitcafe-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-users-api-openapi.yml
- filename: gitcafe-webhooks-api-openapi.yml
  format: yaml
  label: GitCafe Webhooks API
  slug: gitcafe-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 8
method: searched
name: GitCafe Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: GitCafe secures its APIs with apiKey, http, and oauth2 across 8 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: GitCafe
provider_slug: gitcafe
scheme_count: 8
schemes:
- description: Public-client OAuth authorization-code flow for REST operations. Requires S256 PKCE and the exact absolute /api URL as the resource parameter in authorization and token requests. Register a public client using /api/oauth/register. Discover issuer metadata at /.well-known/oauth-authorization-server and protected-resource metadata at /.well-known/oauth-protected-resource/api. Consent restricts scope
  flows:
  - authorizationUrl: /api/oauth/authorize
    flow: authorizationCode
    scopes: 95
    tokenUrl: /api/oauth/token
  name: apiOAuth
  sources:
  - openapi/gitcafe-openapi.yml
  type: oauth2
- description: HttpOnly browser session; sign in to use it on the same origin.
  in: cookie
  name: session
  parameter: gc-session
  sources:
  - openapi/gitcafe-openapi.yml
  type: apiKey
- description: Personal access token or token issued through a device authorization grant. Resource and scope checks still apply.
  name: bearer
  scheme: bearer
  sources:
  - openapi/gitcafe-openapi.yml
  type: http
- description: Email/password, or a grant token as the password. Grant scopes still apply. Does not establish a browser session or recent-human assurance. Do not combine with a session cookie.
  name: basic
  scheme: basic
  sources:
  - openapi/gitcafe-openapi.yml
  type: http
- description: 'Compatibility alternative to Bearer: Authorization: Token <grant token>. Use only one Authorization scheme and do not combine with a session cookie.'
  name: token
  scheme: Token
  sources:
  - openapi/gitcafe-openapi.yml
  type: http
- description: Stripe's computed signature over the unchanged raw request body, not a reusable API key.
  in: header
  name: stripeSignature
  parameter: Stripe-Signature
  sources:
  - openapi/gitcafe-openapi.yml
  type: apiKey
- description: Buildkite's timestamped HMAC over the raw request body, not a reusable API key.
  in: header
  name: buildkiteSignature
  parameter: X-Buildkite-Signature
  sources:
  - openapi/gitcafe-openapi.yml
  type: apiKey
- description: Browser binding for a pending GitHub signup. The callback additionally validates state and the provider authorization code; this is not an API access token.
  in: cookie
  name: githubSignupBinding
  parameter: gc-github-signup
  sources:
  - openapi/gitcafe-openapi.yml
  type: apiKey
slug: gitcafe-authentication
source_filename: gitcafe-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://git.cafe/docs/reference/api.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /api/oauth/authorize\n    tokenUrl: /api/oauth/token\n    scopes: 95\n  description: Public-client OAuth authorization-code flow for REST operations. Requires S256 PKCE and the exact\n    absolute /api URL as the resource parameter in authorization and token requests. Register a public client using\n    /api/oauth/register. Discover issuer metadata at /.well-known/oauth-authorization-server and protected-resource\n    metadata at /.well-known/oauth-protected-resource/api. Consent restricts scope\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: gc-session\n  description: HttpOnly browser session;\
  \ sign in to use it on the same origin.\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Personal access token or token issued through a device authorization grant. Resource and scope checks\n    still apply.\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: basic\n  type: http\n  scheme: basic\n  description: Email/password, or a grant token as the password. Grant scopes still apply. Does not establish a\n    browser session or recent-human assurance. Do not combine with a session cookie.\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: token\n  type: http\n  scheme: Token\n  description: 'Compatibility alternative to Bearer: Authorization: Token <grant token>. Use only one Authorization\n    scheme and do not combine with a session cookie.'\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: stripeSignature\n  type: apiKey\n  in: header\n  parameter: Stripe-Signature\n  description: Stripe's computed signature over\
  \ the unchanged raw request body, not a reusable API key.\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: buildkiteSignature\n  type: apiKey\n  in: header\n  parameter: X-Buildkite-Signature\n  description: Buildkite's timestamped HMAC over the raw request body, not a reusable API key.\n  sources:\n  - openapi/gitcafe-openapi.yml\n- name: githubSignupBinding\n  type: apiKey\n  in: cookie\n  parameter: gc-github-signup\n  description: Browser binding for a pending GitHub signup. The callback additionally validates state and the provider\n    authorization code; this is not an API access token.\n  sources:\n  - openapi/gitcafe-openapi.yml\ndocs: https://git.cafe/docs/reference/api.md\ndocs_urls:\n- https://git.cafe/docs/reference/api.md\n- https://git.cafe/docs/account/personal-access-tokens.md\n- https://git.cafe/docs/account/device-authorization.md\n- https://git.cafe/docs/integrations/sign-in-with-gitcafe.md\ndocs_notes:\n  token_prefix: gct_\n  token_expiry: Tokens start with gct_\
  \ and always expire.\n  cli_login_lifetime: 90 days\n  oidc: GitCafe is an OpenID Connect provider; discovery at https://git.cafe/.well-known/openid-configuration\n  pkce: S256 required\n  max_permissions_per_token: 100\n"
source_yaml_url: https://artifacts.apis.io/gitcafe/authentication/gitcafe-authentication.yml
summary_line: apiKey/http/oauth2 · 8 schemes
tags:
- Company
- Git Hosting
- Code Review
- Pull Requests
- Developer Tools
- Version Control
- CLI
- MCP
---
