---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: glasskube-advisories-api-openapi.yml
  format: yaml
  label: Glasskube Advisories API
  slug: glasskube-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-advisories-api-openapi.yml
- filename: glasskube-applications-api-openapi.yml
  format: yaml
  label: Glasskube Applications API
  slug: glasskube-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-applications-api-openapi.yml
- filename: glasskube-artifacts-api-openapi.yml
  format: yaml
  label: Glasskube Artifacts API
  slug: glasskube-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-artifacts-api-openapi.yml
- filename: glasskube-billing-api-openapi.yml
  format: yaml
  label: Glasskube Billing API
  slug: glasskube-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-billing-api-openapi.yml
- filename: glasskube-controllers-api-openapi.yml
  format: yaml
  label: Glasskube Controllers API
  slug: glasskube-controllers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-controllers-api-openapi.yml
- filename: glasskube-custom-domains-api-openapi.yml
  format: yaml
  label: Glasskube Custom Domains API
  slug: glasskube-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-custom-domains-api-openapi.yml
- filename: glasskube-custom-email-api-openapi.yml
  format: yaml
  label: Glasskube Custom Email API
  slug: glasskube-custom-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-custom-email-api-openapi.yml
- filename: glasskube-custom-oidc-providers-api-openapi.yml
  format: yaml
  label: Glasskube Custom OIDC Providers API
  slug: glasskube-custom-oidc-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-custom-oidc-providers-api-openapi.yml
- filename: glasskube-customers-api-openapi.yml
  format: yaml
  label: Glasskube Customers API
  slug: glasskube-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-customers-api-openapi.yml
- filename: glasskube-deployments-api-openapi.yml
  format: yaml
  label: Glasskube Deployments API
  slug: glasskube-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-deployments-api-openapi.yml
- filename: glasskube-files-api-openapi.yml
  format: yaml
  label: Glasskube Files API
  slug: glasskube-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-files-api-openapi.yml
- filename: glasskube-licensing-api-openapi.yml
  format: yaml
  label: Glasskube Licensing API
  slug: glasskube-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-licensing-api-openapi.yml
- filename: glasskube-notifications-api-openapi.yml
  format: yaml
  label: Glasskube Notifications API
  slug: glasskube-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-notifications-api-openapi.yml
- filename: glasskube-organizations-api-openapi.yml
  format: yaml
  label: Glasskube Organizations API
  slug: glasskube-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-organizations-api-openapi.yml
- filename: glasskube-partners-api-openapi.yml
  format: yaml
  label: Glasskube Partners API
  slug: glasskube-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-partners-api-openapi.yml
- filename: glasskube-portal-api-openapi.yml
  format: yaml
  label: Glasskube Portal API
  slug: glasskube-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-portal-api-openapi.yml
- filename: glasskube-secrets-api-openapi.yml
  format: yaml
  label: Glasskube Secrets API
  slug: glasskube-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-secrets-api-openapi.yml
- filename: glasskube-security-api-openapi.yml
  format: yaml
  label: Glasskube Security API
  slug: glasskube-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-security-api-openapi.yml
- filename: glasskube-settings-api-openapi.yml
  format: yaml
  label: Glasskube Settings API
  slug: glasskube-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-settings-api-openapi.yml
- filename: glasskube-sidebar-links-api-openapi.yml
  format: yaml
  label: Glasskube Sidebar Links API
  slug: glasskube-sidebar-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-sidebar-links-api-openapi.yml
- filename: glasskube-support-bundles-api-openapi.yml
  format: yaml
  label: Glasskube Support Bundles API
  slug: glasskube-support-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-support-bundles-api-openapi.yml
- filename: glasskube-users-api-openapi.yml
  format: yaml
  label: Glasskube Users API
  slug: glasskube-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glasskube/openapi/glasskube-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Glasskube Authentication
name_suffix: Authentication
oauth_flows: []
overview: Glasskube secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Glasskube
provider_slug: glasskube
scheme_count: 2
schemes:
- description: 'Provide a PAT using the Authorization header and adding the AccessToken prefix.


    Example: `Authorization: AccessToken distr-xxxxxx_yyyyyy`'
  docs_quote: To authenticate with the Distr API, you need to use a Personal Access Token.
  in: header
  name: accessToken
  parameter: Authorization
  prefix: AccessToken
  sources:
  - openapi/glasskube-openapi.yml
  - https://distr.sh/docs/integrations/api/
  token_format: distr-<prefix>_<second-part>; both parts digits and letters only, ending in a six character checksum
  type: apiKey
- name: bearer
  note: Declared in the OpenAPI; the docs do not describe when a bearer token is used for the public API (the self-hosting docs say JWT_SECRET signs user sessions and the access tokens controllers call the API with).
  scheme: Bearer
  sources:
  - openapi/glasskube-openapi.yml
  type: http
slug: glasskube-authentication
source_filename: glasskube-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://distr.sh/docs/integrations/api/\ndocs: https://distr.sh/docs/integrations/personal-access-token/\ndocs_api: https://distr.sh/docs/integrations/api/\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  primary: 'Personal Access Token sent as \"Authorization: AccessToken <token>\"'\nschemes:\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  prefix: AccessToken\n  description: |-\n    Provide a PAT using the Authorization header and adding the AccessToken prefix.\n\n    Example: `Authorization: AccessToken distr-xxxxxx_yyyyyy`\n  token_format: 'distr-<prefix>_<second-part>; both parts digits and letters only, ending in a six character checksum'\n  docs_quote: To authenticate with the Distr API, you need to use a Personal Access Token.\n  sources:\n  - openapi/glasskube-openapi.yml\n  - https://distr.sh/docs/integrations/api/\n- name: bearer\n  type: http\n  scheme: Bearer\n\
  \  note: Declared in the OpenAPI; the docs do not describe when a bearer token is used for the public API (the self-hosting docs say JWT_SECRET signs user sessions and the access tokens controllers call the API with).\n  sources:\n  - openapi/glasskube-openapi.yml\ntoken_management:\n  created_in: Distr web interface, Personal Access Tokens page (https://app.distr.sh/settings/access-tokens)\n  bound_to: the creating user and the organization it was created in\n  expiry: optional expiry date set at creation; cannot be changed later\n  role_scoping: Role defaults to Inherit; can be lowered to Administrator, User or Viewer (never above the user's own role). The effective role is the lower of the PAT's role and the user's current role.\n  shown_once: true\n  storage: Distr only stores a hash of the second part of the token\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/glasskube/authentication/glasskube-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Software Distribution
- Self-Hosted
- Kubernetes
- Docker
- Open Source
- License Management
- Artifact Registry
- DevOps
---
