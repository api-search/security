---
anonymous_access: false
api_key_in: []
api_specs:
- filename: symantec-administrators-api-openapi.yml
  format: yaml
  label: Symantec Administrators API
  slug: symantec-administrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-administrators-api-openapi.yml
- filename: symantec-api-version-api-openapi.yml
  format: yaml
  label: Symantec API Version API
  slug: symantec-api-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-api-version-api-openapi.yml
- filename: symantec-authentication-api-openapi.yml
  format: yaml
  label: Symantec Authentication API
  slug: symantec-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-authentication-api-openapi.yml
- filename: symantec-computers-api-openapi.yml
  format: yaml
  label: Symantec Computers API
  slug: symantec-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-computers-api-openapi.yml
- filename: symantec-groups-api-openapi.yml
  format: yaml
  label: Symantec Groups API
  slug: symantec-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symantec/openapi/symantec-groups-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Symantec Authentication
name_suffix: Authentication
oauth_flows: []
overview: Symantec secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Symantec
provider_slug: symantec
scheme_count: 2
schemes:
- description: Bearer token obtained from the /identity/authenticate endpoint
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/symantec-administrators-api-openapi.yml
  - openapi/symantec-api-version-api-openapi.yml
  - openapi/symantec-authentication-api-openapi.yml
  - openapi/symantec-computers-api-openapi.yml
  - openapi/symantec-groups-api-openapi.yml
  type: http
- api: symantec:ses-api
  description: 'SES: an OAuth Credentials value from the SES console is sent in the authorization header with grant_type=client_credentials to POST {{serverURL}}/v1/oauth2/tokens; the returned JWT is used as a Bearer token. Docs state the legacy path is served from the platform endpoint POST /common/v1/oauth2/tokens.'
  flow: clientCredentials
  name: SES OAuth client credentials
  sources:
  - https://apidocs.securitycloud.symantec.com/resources/configs/_markdown/ses_auth.md
  tokenUrl: https://api.sep.securitycloud.symantec.com/v1/oauth2/tokens
  type: oauth2
slug: symantec-authentication
source_filename: symantec-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://apidocs.securitycloud.symantec.com/resources/configs/_markdown/ses_auth.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Bearer token obtained from the /identity/authenticate endpoint\n  sources:\n  - openapi/symantec-administrators-api-openapi.yml\n  - openapi/symantec-api-version-api-openapi.yml\n  - openapi/symantec-authentication-api-openapi.yml\n  - openapi/symantec-computers-api-openapi.yml\n  - openapi/symantec-groups-api-openapi.yml\n- name: SES OAuth client credentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://api.sep.securitycloud.symantec.com/v1/oauth2/tokens\n  description: 'SES: an OAuth Credentials value from the SES console is sent in the\n    authorization header with grant_type=client_credentials to POST {{serverURL}}/v1/oauth2/tokens;\n    the returned JWT is used as a Bearer token. Docs state the legacy\
  \ path is served\n    from the platform endpoint POST /common/v1/oauth2/tokens.'\n  api: symantec:ses-api\n  sources:\n  - https://apidocs.securitycloud.symantec.com/resources/configs/_markdown/ses_auth.md\ndocs: https://apidocs.securitycloud.symantec.com/resources/configs/_markdown/ses_auth.md\nderived_from: openapi/ (SEPM bearer scheme)\n"
source_yaml_url: https://artifacts.apis.io/symantec/authentication/symantec-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Broadcom
- Cybersecurity
- DLP
- Endpoint Detection and Response
- Endpoint Security
- Security
- Symantec
- Fortune 500
---
