---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tuition-io-openapi-generated.yml
  format: yaml
  label: Tuition.io API
  slug: tuition-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuition-io/openapi/_ae-authored/tuition-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tuition.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tuition.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tuition.io
provider_slug: tuition-io
scheme_count: 2
schemes:
- description: 'The public key component of the credential pair that Tuition.io issues. Example header - "x-api-key: meowmeowmeow" (verbatim example value from the docs).'
  in: header
  name: x-api-key
  type: apiKey
- algorithm: HS512
  description: A JWT the caller mints and signs with the secret component of the API key using HS512. The docs' "Build Your Own Token" section shows Ruby and bash examples. Required JWT claims are iat (issued-at, seconds since epoch, no older than 1 year and not in the future) and exp (expiration); optional claims are id (authenticated user ID) and iss (issuer label). The docs recommend expirations of a few minutes.
  format: jwt
  in: header
  name: tio-auth-token
  type: apiKey
slug: tuition-io-authentication
source_filename: tuition-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://tuitionio.github.io/api-docs/#authentication\ndocs: https://tuitionio.github.io/api-docs/#authentication\nsummary: >-\n  The Tuition.io API requires TWO headers on every request: a public API key\n  (x-api-key) plus a short-lived authentication token (tio-auth-token) that\n  the caller must compute itself. The token is a JWT signed with HS512 using\n  the \"secret\" component of the API key. Both credentials are issued by\n  Tuition.io; there is no OAuth, no browser flow and no refresh-token endpoint.\nschemes:\n  - type: apiKey\n    name: x-api-key\n    in: header\n    description: >-\n      The public key component of the credential pair that Tuition.io issues.\n      Example header - \"x-api-key: meowmeowmeow\" (verbatim example value from the docs).\n  - type: apiKey\n    name: tio-auth-token\n    in: header\n    description: >-\n      A JWT the caller mints and signs with the secret component of the API\n     \
  \ key using HS512. The docs' \"Build Your Own Token\" section shows Ruby and\n      bash examples. Required JWT claims are iat (issued-at, seconds since\n      epoch, no older than 1 year and not in the future) and exp (expiration);\n      optional claims are id (authenticated user ID) and iss (issuer label).\n      The docs recommend expirations of a few minutes.\n    format: jwt\n    algorithm: HS512\nnotes:\n  - The docs do NOT document OAuth 2.0, OIDC, mTLS, HTTP Basic, session cookies or SAML for this API.\n  - Credential provisioning is not self-service: the docs show example key material (\"meowmeowmeow\" / \"purrrrrfectt\") that Tuition.io \"provides you with\".\n  - All API calls shown in the Companies, Employees, Workspaces and Agents sections carry BOTH headers; the generated OpenAPI contract (openapi/_ae-authored/) declares only the x-api-key half because an OpenAPI apiKey scheme does not model a self-signed bearer requirement - the full requirement is documented here.\nauth_errors_documented:\n\
  \  - problem: Invalid Signature\n    status: 403\n    message: Invalid JWT token. Make sure algorithm and JWT secret match.\n  - problem: Issued At (iat) Invalid\n    status: 403\n    message: The token does not have a valid \"issued at\" time.\n  - problem: Expired Token\n    status: 401\n    message: The token has expired.\n  - problem: Wrong Encoding Algorithm\n    status: 403\n    message: Invalid JWT token. Make sure algorithm and JWT secret match.\n  - problem: Missing Token\n    status: 400\n    message: Missing Authentication Token\n  - problem: Missing / Invalid API Key\n    status: 400\n    message: Invalid API Key\n"
source_yaml_url: https://artifacts.apis.io/tuition-io/authentication/tuition-io-authentication.yml
summary_line: 2 schemes
tags:
- Employer Benefits
- Student Loan Repayment
- Tuition Assistance
- Financial Wellness
- PSLF
- SECURE 2.0
- Education
- HR Technology
---
