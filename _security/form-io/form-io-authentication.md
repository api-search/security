---
anonymous_access: false
api_key_in: []
api_specs:
- filename: form-io-openapi-from-postman.yml
  format: yaml
  label: Form.io API
  slug: form-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/form-io/openapi/_ae-authored/form-io-openapi-from-postman.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Form.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Form.io declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Form.io
provider_slug: form-io
scheme_count: 4
schemes:
- description: Form.io uses JSON Web Tokens for all aspects of user authentication. A Login action on a login form issues a JWT for the authenticated resource submission, returned in the x-jwt-token response header and sent on every subsequent request. Logging out invalidates the session and all outstanding JWTs for it.
  header: x-jwt-token
  in: header
  name: jwtToken
  type: apiKey
- description: Project API key; the Form.io MCP server attaches it as x-token when FORMIO_API_KEY is set.
  header: x-token
  in: header
  name: apiKey
  source: https://github.com/formio/ai#authentication
  type: apiKey
- description: Admin key header used on server-level requests in the Server API section of the Form.io Postman collection.
  header: x-admin-key
  in: header
  name: adminKey
  source: postman/form-io-api.postman_collection.json
  type: apiKey
- description: Deployed Enterprise customers can forge their own JWTs signed with the deployment's JWT_SECRET to SSO users into Form.io without Form.io user accounts (Custom JWT Authentication). Sent as the x-jwt-token header.
  header: x-jwt-token
  in: header
  name: customJwt
  type: apiKey
slug: form-io-authentication
source_filename: form-io-authentication.yml
source_heading: Authentication Profile
source_url: https://help.form.io/dev/authentication-and-authorization
source_yaml: "name: Form.io authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://help.form.io/dev/authentication-and-authorization\ndocs: https://help.form.io/dev/authentication-and-authorization\nsources:\n- https://help.form.io/dev/authentication-and-authorization\n- postman/form-io-api.postman_collection.json (Authentication section, https://apidocs.form.io/)\n- https://github.com/formio/ai#authentication\nschemes:\n- name: jwtToken\n  type: apiKey\n  in: header\n  header: x-jwt-token\n  description: Form.io uses JSON Web Tokens for all aspects of user authentication. A Login action on a login form issues\n    a JWT for the authenticated resource submission, returned in the x-jwt-token response header and sent on every subsequent\n    request. Logging out invalidates the session and all outstanding JWTs for it.\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-token\n  description: Project API key; the Form.io MCP server attaches it as x-token when FORMIO_API_KEY\
  \ is set.\n  source: https://github.com/formio/ai#authentication\n- name: adminKey\n  type: apiKey\n  in: header\n  header: x-admin-key\n  description: Admin key header used on server-level requests in the Server API section of the Form.io Postman collection.\n  source: postman/form-io-api.postman_collection.json\n- name: customJwt\n  type: apiKey\n  description: Deployed Enterprise customers can forge their own JWTs signed with the deployment's JWT_SECRET to SSO users\n    into Form.io without Form.io user accounts (Custom JWT Authentication). Sent as the x-jwt-token header.\n  in: header\n  header: x-jwt-token\nidentity_providers:\n- name: OpenID Connect\n  docs: https://help.form.io/dev/authentication-and-authorization/oauth\n- name: SAML\n  docs: https://help.form.io/dev/authentication-and-authorization/saml\n- name: LDAP\n  docs: https://help.form.io/dev/authentication-and-authorization/ldap\n- name: Email (passwordless token)\n  docs: https://help.form.io/dev/authentication-and-authorization/email-authentication\n\
  - name: Two-factor authentication\n  docs: https://help.form.io/dev/authentication-and-authorization/resource-based-authentication/two-factor-authentication\ntoken_exchange: OIDC Token Swap exchanges an identity provider token for a Form.io JWT (documented in the Postman collection\n  Authentication section).\n"
source_yaml_url: https://artifacts.apis.io/form-io/authentication/form-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Forms
- Form Builder
- Low-Code
- Data Management
- PDF
- Self-Hosted
- MCP
- Regulated Industries
---
