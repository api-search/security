---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: causaLens Authentication
name_suffix: Authentication
oauth_flows: []
overview: causaLens declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: causaLens
provider_slug: causalens
scheme_count: 4
schemes:
- bearer_format: JWT
  default: true
  description: Session JWT verified by the /verify-session route. Extracted with FastAPI HTTPBearer; HTTPBearer(auto_error=False) is used where the credential is optional and HTTPBearer() where it is mandatory.
  header: Authorization
  id: sessionToken
  in: header
  scheme: bearer
  type: http
- description: Refresh token supplied as a cookie to the /refresh-token route, which returns a new session token plus a new refresh-token cookie.
  id: refreshToken
  in: cookie
  type: apiKey
- description: Dara supports OIDC-backed authentication; the changelog records OpenTelemetry instrumentation covering "authentication and OIDC" as a first-class code path.
  evidence: https://raw.githubusercontent.com/causalens/dara/master/packages/dara-core/changelog.md
  id: oidc
  type: openIdConnect
- description: BasicAuth configuration for local/simple deployments (dara.core.auth.basic).
  evidence: https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/basic
  id: basic
  scheme: basic
  type: http
slug: causalens-authentication
source_filename: causalens-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-08-09'\nmethod: searched\nsource: https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/routes\ndocs: https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/base\nscope: Dara open-source application framework. The commercial decisionOS platform's auth model is documented\n  only behind the login wall at docs.causalens.com and is therefore NOT described here.\nsummary: Dara applications authenticate with a bearer JWT session token carried in the HTTP Authorization\n  header, paired with a cookie-borne refresh token. Endpoints registered through the dara.core.http decorators\n  are authenticated by default (authenticated=True), which attaches the framework security dependency;\n  setting authenticated=False opts an endpoint out. Dara ships pluggable auth backends, including a basic\n  username/password configuration and an OIDC integration.\nsecurity_schemes: &id001\n- id: sessionToken\n  type: http\n  scheme: bearer\n  bearer_format:\
  \ JWT\n  in: header\n  header: Authorization\n  description: Session JWT verified by the /verify-session route. Extracted with FastAPI HTTPBearer; HTTPBearer(auto_error=False)\n    is used where the credential is optional and HTTPBearer() where it is mandatory.\n  default: true\n- id: refreshToken\n  type: apiKey\n  in: cookie\n  description: Refresh token supplied as a cookie to the /refresh-token route, which returns a new session\n    token plus a new refresh-token cookie.\n- id: oidc\n  type: openIdConnect\n  description: Dara supports OIDC-backed authentication; the changelog records OpenTelemetry instrumentation\n    covering \"authentication and OIDC\" as a first-class code path.\n  evidence: https://raw.githubusercontent.com/causalens/dara/master/packages/dara-core/changelog.md\n- id: basic\n  type: http\n  scheme: basic\n  description: BasicAuth configuration for local/simple deployments (dara.core.auth.basic).\n  evidence: https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/basic\n\
  routes:\n- path: /verify-session\n  method: POST\n  description: Verify that the request carries a valid session JWT. Designed to be applied as a FastAPI\n    dependency on routes that require a session.\n- path: /refresh-token\n  method: POST\n  description: Exchange a refresh-token cookie for a new session token and a new refresh-token cookie.\ncontext_accessors:\n- name: USER\n  import: from dara.core.auth import USER\n  description: Current authenticated user; None on unsecured endpoints.\n- name: SESSION\n  import: from dara.core.auth import SESSION\n  description: Current session id; None on unsecured endpoints.\nsigning:\n  secret_env: JWT_SECRET\n  notes: Production and Docker deployments are documented as needing JWT_SECRET set. Local development\n    reuses a generated development signing key from the user cache when no secret is set. Session storage\n    is configurable via config.auth_session_backend with InMemoryAuthSessionBackend (default) and FileAuthSessionBackend\n   \
  \ built in.\n  evidence: https://raw.githubusercontent.com/causalens/dara/master/packages/dara-core/changelog.md\noauth_scopes: none\nnotes: No OAuth 2.0 authorization-server metadata is published on any causaLens host (/.well-known/oauth-authorization-server\n  returns 404 on every host that answers honestly). Dara has no scope surface, so scopes/ is intentionally\n  not emitted.\nschemes: *id001\ndocs_urls:\n- https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/base\n- https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/basic\n- https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/definitions\n- https://dara.causalens.com/docs/generated/dara/reference/dara/core/auth/routes\n- https://dara.causalens.com/docs/generated/dara/docs/advanced/custom-endpoints\n"
source_yaml_url: https://artifacts.apis.io/causalens/authentication/causalens-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- Causal AI
- Machine Learning
- Data Science
- Decision Intelligence
- Analytics
- Agents
- Open Source
- Python
- Self-Hosted
- Digital Workers
---
