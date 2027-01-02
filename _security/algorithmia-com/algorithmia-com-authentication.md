---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: algorithmia-com-admin-api-openapi.yml
  format: yaml
  label: Algorithmia Admin API
  slug: algorithmia-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-admin-api-openapi.yml
- filename: algorithmia-com-algorithms-api-openapi.yml
  format: yaml
  label: Algorithmia Algorithms API
  slug: algorithmia-com-algorithms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-algorithms-api-openapi.yml
- filename: algorithmia-com-auth-api-openapi.yml
  format: yaml
  label: Algorithmia Auth API
  slug: algorithmia-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-auth-api-openapi.yml
- filename: algorithmia-com-builds-api-openapi.yml
  format: yaml
  label: Algorithmia Builds API
  slug: algorithmia-com-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-builds-api-openapi.yml
- filename: algorithmia-com-connections-api-openapi.yml
  format: yaml
  label: Algorithmia Connections API
  slug: algorithmia-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-connections-api-openapi.yml
- filename: algorithmia-com-connectors-api-openapi.yml
  format: yaml
  label: Algorithmia Connectors API
  slug: algorithmia-com-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-connectors-api-openapi.yml
- filename: algorithmia-com-data-api-openapi.yml
  format: yaml
  label: Algorithmia Data API
  slug: algorithmia-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-data-api-openapi.yml
- filename: algorithmia-com-eventlisteners-api-openapi.yml
  format: yaml
  label: Algorithmia Eventlisteners API
  slug: algorithmia-com-eventlisteners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-eventlisteners-api-openapi.yml
- filename: algorithmia-com-frontend-api-openapi.yml
  format: yaml
  label: Algorithmia Frontend API
  slug: algorithmia-com-frontend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-frontend-api-openapi.yml
- filename: algorithmia-com-invites-api-openapi.yml
  format: yaml
  label: Algorithmia Invites API
  slug: algorithmia-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-invites-api-openapi.yml
- filename: algorithmia-com-notifications-api-openapi.yml
  format: yaml
  label: Algorithmia Notifications API
  slug: algorithmia-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-notifications-api-openapi.yml
- filename: algorithmia-com-organizations-api-openapi.yml
  format: yaml
  label: Algorithmia Organizations API
  slug: algorithmia-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-organizations-api-openapi.yml
- filename: algorithmia-com-registries-api-openapi.yml
  format: yaml
  label: Algorithmia Registries API
  slug: algorithmia-com-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-registries-api-openapi.yml
- filename: algorithmia-com-reservations-api-openapi.yml
  format: yaml
  label: Algorithmia Reservations API
  slug: algorithmia-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-reservations-api-openapi.yml
- filename: algorithmia-com-scm-api-openapi.yml
  format: yaml
  label: Algorithmia Scm API
  slug: algorithmia-com-scm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-scm-api-openapi.yml
- filename: algorithmia-com-secrets-api-openapi.yml
  format: yaml
  label: Algorithmia Secrets API
  slug: algorithmia-com-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-secrets-api-openapi.yml
- filename: algorithmia-com-style-api-openapi.yml
  format: yaml
  label: Algorithmia Style API
  slug: algorithmia-com-style-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-style-api-openapi.yml
- filename: algorithmia-com-usage-api-openapi.yml
  format: yaml
  label: Algorithmia Usage API
  slug: algorithmia-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-usage-api-openapi.yml
- filename: algorithmia-com-users-api-openapi.yml
  format: yaml
  label: Algorithmia Users API
  slug: algorithmia-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algorithmia-com/openapi/algorithmia-com-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: searched
name: Algorithmia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Algorithmia secures its APIs with apiKey across 7 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Algorithmia
provider_slug: algorithmia-com
scheme_count: 7
schemes:
- in: cookie
  name: CookieAuth
  parameter: ALGO_SESSION{cookieNameSuffix}
  sources:
  - openapi/algorithmia-com-openapi.yml
  type: apiKey
- description: 'Standard API key. Docs: "provide your API key via an `Authorization` header with the prefix `Simple`."'
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  prefix: Simple
  sources:
  - openapi/algorithmia-com-openapi.yml
  - https://github.com/algorithmiaio/api-docs/blob/master/source/index.html.md
  type: apiKey
- description: 'Admin API key for admin-only endpoints such as /users and /organizations. Docs: "Admin API keys may only interact with admin endpoints. Endpoints accessible to standard API keys may not be accessed by admin API keys."'
  in: header
  name: AdminApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/algorithmia-com-openapi.yml
  - https://github.com/algorithmiaio/dev-center/blob/develop/_pages/platform/customizing-api-keys.md
  type: apiKey
- in: header
  name: GithubAuth
  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller credential.
  parameter: X-Hub-Signature
  sources:
  - openapi/algorithmia-com-openapi.yml
  type: apiKey
- in: header
  name: GithubEventIdentification
  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller credential.
  parameter: X-GitHub-Event
  sources:
  - openapi/algorithmia-com-openapi.yml
  type: apiKey
- in: header
  name: XGitlabEvent
  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller credential.
  parameter: X-Gitlab-Event
  sources:
  - openapi/algorithmia-com-openapi.yml
  type: apiKey
- in: header
  name: XBitbucketKey
  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller credential.
  parameter: X-Event-Key
  sources:
  - openapi/algorithmia-com-openapi.yml
  type: apiKey
slug: algorithmia-com-authentication
source_filename: algorithmia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://github.com/algorithmiaio/api-docs/blob/master/source/index.html.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: CookieAuth\n  type: apiKey\n  in: cookie\n  parameter: ALGO_SESSION{cookieNameSuffix}\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  prefix: Simple\n  description: 'Standard API key. Docs: \"provide your API key via an `Authorization` header with the prefix `Simple`.\"'\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  - https://github.com/algorithmiaio/api-docs/blob/master/source/index.html.md\n- name: AdminApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  - https://github.com/algorithmiaio/dev-center/blob/develop/_pages/platform/customizing-api-keys.md\n  description: 'Admin API key for admin-only\
  \ endpoints such as /users and /organizations. Docs: \"Admin API keys\n    may only interact with admin endpoints. Endpoints accessible to standard API keys may not be accessed by admin\n    API keys.\"'\n- name: GithubAuth\n  type: apiKey\n  in: header\n  parameter: X-Hub-Signature\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller\n    credential.\n- name: GithubEventIdentification\n  type: apiKey\n  in: header\n  parameter: X-GitHub-Event\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller\n    credential.\n- name: XGitlabEvent\n  type: apiKey\n  in: header\n  parameter: X-Gitlab-Event\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller\n\
  \    credential.\n- name: XBitbucketKey\n  type: apiKey\n  in: header\n  parameter: X-Event-Key\n  sources:\n  - openapi/algorithmia-com-openapi.yml\n  note: Inbound SCM webhook verification/identification headers on the SCM webhook receiver operations, not a caller\n    credential.\ndocs: https://algorithmia.com/developers/api/#authentication\nkey_permissions:\n  source: https://github.com/algorithmiaio/dev-center/blob/develop/_pages/platform/customizing-api-keys.md\n  note: API keys are not OAuth-scoped; each key carries ACL-style permissions configured in the web console.\n  options:\n  - name: Whitelist Algorithms\n    values:\n    - algo://*\n    - algo://foo/*\n    - algo://foo/bar/*\n    default: For security reasons, API keys can't call any algorithms on the platform by default.\n  - name: Caller origin & hostname\n    values:\n    - native clients\n    - web browser (CORS, optional referrer hostname restriction)\n  - name: Data API Access\n    values:\n    - No Access\n    - Read\
  \ Only\n    - Read & Write\n    default: By default, when you create a new API key, data access is set to \"No Access\".\n  - name: Algorithm Management\n    description: controls whether the key can create, compile and publish algorithms on the owner's behalf\nenterprise_sso:\n  source: https://github.com/algorithmiaio/dev-center/blob/develop/_pages/integrations.md\n  protocols:\n  - JWT/JWKS\n  - OpenID Connect (OIDC)\n  - SAML 2.0\n  note: Enterprise-only SSO for the web platform, not an API credential.\ndocs_api_keys: https://github.com/algorithmiaio/dev-center/blob/develop/_pages/platform/customizing-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/algorithmia-com/authentication/algorithmia-com-authentication.yml
summary_line: apiKey · 7 schemes
tags:
- Company
- Machine Learning
- MLOps
- Model Deployment
- Serverless
- Artificial Intelligence
- Acquired
---
