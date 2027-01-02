---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scoutforschools-com-access-tokens-api-openapi.yml
  format: yaml
  label: Scout Access tokens API
  slug: scoutforschools-com-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-access-tokens-api-openapi.yml
- filename: scoutforschools-com-attendance-api-openapi.yml
  format: yaml
  label: Scout Attendance API
  slug: scoutforschools-com-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-attendance-api-openapi.yml
- filename: scoutforschools-com-enrollment-invitations-api-openapi.yml
  format: yaml
  label: Scout Enrollment invitations API
  slug: scoutforschools-com-enrollment-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-invitations-api-openapi.yml
- filename: scoutforschools-com-enrollment-submissions-api-openapi.yml
  format: yaml
  label: Scout Enrollment submissions API
  slug: scoutforschools-com-enrollment-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-submissions-api-openapi.yml
- filename: scoutforschools-com-master-agreements-api-openapi.yml
  format: yaml
  label: Scout Master agreements API
  slug: scoutforschools-com-master-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-master-agreements-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-1-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.1 API
  slug: scoutforschools-com-oneroster-1-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-1-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-2-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.2 API
  slug: scoutforschools-com-oneroster-1-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-2-api-openapi.yml
- filename: scoutforschools-com-staff-associations-api-openapi.yml
  format: yaml
  label: Scout Staff associations API
  slug: scoutforschools-com-staff-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-staff-associations-api-openapi.yml
auth_types: []
description: Scout API authentication
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Scout Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scout declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Scout
provider_slug: scoutforschools-com
scheme_count: 3
schemes:
- evidence: The Scout API uses the OAuth 2.0 **client credentials** grant.
  flows:
  - client_credentials
  how_to_obtain: Contact your Scout representative to request an API client (client_id and client_secret).
  name: OAuth 2.0 Client Credentials
  scopes:
  - oneroster-orgs
  - oneroster-schools
  - oneroster-academic-sessions
  - oneroster-classes
  - oneroster-courses
  - oneroster-enrollments
  - oneroster-students
  - oneroster-teachers
  - oneroster-users
  - oneroster-parents
  - oneroster-demographics
  - attendance-daily
  - enrollment-invitations
  - enrollment-submissions
  - master-agreements
  - student-tags
  - student-staff-associations
  token_url: https://api.teachwithscout.com/v1/oauth/token
  type: oauth2
- evidence: Send the token in the `Authorization` header.
  header: Authorization
  how_to_obtain: Exchange client_id and client_secret at the token endpoint to receive an access token.
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: Pass the credentials with HTTP Basic auth (recommended) or as `client_id` / `client_secret` form fields.
  header: Authorization
  how_to_obtain: Use the API client’s client_id as the username and client_secret as the password.
  location: header
  name: Basic Auth for Token Request
  token_url: https://api.teachwithscout.com/v1/oauth/token
  type: http-basic
slug: scoutforschools-com-authentication
source_filename: scoutforschools-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scoutforschools.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scoutforschools.com/api-reference/authentication.md\nsources:\n- https://docs.scoutforschools.com/api-reference/authentication.md\n- https://docs.scoutforschools.com/api-reference/access-tokens/oauth-20-token-endpoint.md\n- https://docs.scoutforschools.com/api-reference/access-tokens/oneroster-11-token-endpoint-alias-of-oauthtoken.md\n- https://docs.scoutforschools.com/api-reference/access-tokens/oneroster-12-token-endpoint-alias-of-oauthtoken.md\ndescription: Scout API authentication\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: The Scout API uses the OAuth 2.0 **client credentials** grant.\n  flows:\n  - client_credentials\n  token_url: https://api.teachwithscout.com/v1/oauth/token\n  scopes:\n  - oneroster-orgs\n  - oneroster-schools\n  - oneroster-academic-sessions\n  - oneroster-classes\n  - oneroster-courses\n  - oneroster-enrollments\n\
  \  - oneroster-students\n  - oneroster-teachers\n  - oneroster-users\n  - oneroster-parents\n  - oneroster-demographics\n  - attendance-daily\n  - enrollment-invitations\n  - enrollment-submissions\n  - master-agreements\n  - student-tags\n  - student-staff-associations\n  how_to_obtain: Contact your Scout representative to request an API client (client_id and client_secret).\n- type: http-bearer\n  name: Bearer Token\n  evidence: Send the token in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Exchange client_id and client_secret at the token endpoint to receive an access token.\n- type: http-basic\n  name: Basic Auth for Token Request\n  evidence: Pass the credentials with HTTP Basic auth (recommended) or as `client_id` / `client_secret` form fields.\n  location: header\n  header: Authorization\n  token_url: https://api.teachwithscout.com/v1/oauth/token\n  how_to_obtain: Use the API client’s client_id as the username and client_secret as the\
  \ password.\ndocs: https://docs.scoutforschools.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/scoutforschools-com/authentication/scoutforschools-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Education
- K-12
- Student Information System
- OneRoster
- Rostering
- Enrollment
- Attendance
---
