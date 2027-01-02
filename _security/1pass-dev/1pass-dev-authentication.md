---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1pass-dev-developer-api-openapi.yml
  format: yaml
  label: 1pass Developer API
  slug: 1pass-dev-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-developer-api-openapi.yml
- filename: 1pass-dev-devices-api-openapi.yml
  format: yaml
  label: 1pass Devices API
  slug: 1pass-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-devices-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 API
  slug: 1pass-dev-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-qr-login-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 / QR Login API
  slug: 1pass-dev-oauth-2-0-qr-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-qr-login-api-openapi.yml
- filename: 1pass-dev-oidc-api-openapi.yml
  format: yaml
  label: 1pass OIDC API
  slug: 1pass-dev-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oidc-api-openapi.yml
- filename: 1pass-dev-passkey-api-openapi.yml
  format: yaml
  label: 1pass Passkey API
  slug: 1pass-dev-passkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-passkey-api-openapi.yml
- filename: 1pass-dev-personal-api-api-openapi.yml
  format: yaml
  label: 1pass Personal API
  slug: 1pass-dev-personal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-personal-api-api-openapi.yml
- filename: 1pass-dev-push-api-openapi.yml
  format: yaml
  label: 1pass Push API
  slug: 1pass-dev-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-push-api-openapi.yml
- filename: 1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
  format: yaml
  label: 1pass QR Login (Internal — Mobile App) API
  slug: 1pass-dev-qr-login-internal-mobile-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
- filename: 1pass-dev-session-api-openapi.yml
  format: yaml
  label: 1pass Session API
  slug: 1pass-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-session-api-openapi.yml
- filename: 1pass-dev-sso-api-openapi.yml
  format: yaml
  label: 1pass SSO API
  slug: 1pass-dev-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-sso-api-openapi.yml
- filename: 1pass-dev-verification-api-openapi.yml
  format: yaml
  label: 1pass Verification API
  slug: 1pass-dev-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-verification-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 1pass Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1pass declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: 1pass
provider_slug: 1pass-dev
scheme_count: 2
schemes:
- evidence: 'Authorization : Bearer <익명 사용자 A 의 PAK>'
  header: Authorization
  how_to_obtain: PAK issued to the anonymous user after bootstrapping; used as Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
- evidence: '인증: 기본 unauthenticated (CSRF-skip, host-unlocked — /oauth/token 과 동일한 server-to-server surface).'
  how_to_obtain: No authentication required for the Dynamic Client Registration endpoint unless the server is configured to require an initial access token.
  name: none
  type: other
slug: 1pass-dev-authentication
source_filename: 1pass-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.1pass.dev/oauth/anonymous-account-swap
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.1pass.dev/oauth/anonymous-account-swap\nsources:\n- https://docs.1pass.dev/oauth/anonymous-account-swap\n- https://docs.1pass.dev/oauth/anonymous-grants\n- https://docs.1pass.dev/oauth/back-channel-logout\n- https://docs.1pass.dev/oauth/dcr\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization : Bearer <익명 사용자 A 의 PAK>'\n  location: header\n  header: Authorization\n  how_to_obtain: PAK issued to the anonymous user after bootstrapping; used as Bearer token in the Authorization header.\n- type: other\n  name: none\n  evidence: '인증: 기본 unauthenticated (CSRF-skip, host-unlocked — /oauth/token 과 동일한 server-to-server surface).'\n  how_to_obtain: No authentication required for the Dynamic Client Registration endpoint unless the server is configured to require an initial\n    access token.\ndocs: https://docs.1pass.dev/oauth/anonymous-account-swap\n"
source_yaml_url: https://artifacts.apis.io/1pass-dev/authentication/1pass-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Identity
- Authentication
- OAuth
- OpenID Connect
- Passkeys
- Social Login
- SSO
- MCP
- South Korea
---
