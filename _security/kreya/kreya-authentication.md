---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kreya-openapi-generated.yml
  format: yaml
  label: Kreya API
  slug: kreya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreya/openapi/_ae-authored/kreya-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by Kreya as documented.
kind: authentication
layout: security
mechanism_count: 9
method: searched
name: Kreya Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kreya declares 9 security scheme(s) across its OpenAPI definitions.
provider_name: Kreya
provider_slug: kreya
scheme_count: 9
schemes:
- evidence: To add a basic authentication configuration, choose the type Basic , enter your username and password, then click Save .
  header: Authorization
  location: header
  name: Basic authentication
  type: http-basic
- evidence: To add an authentication configuration for OAuth2 or OpenID-Connect, choose the type OAuth2 / OpenID-Connect . Enter the required values.
  flows:
  - authorization_code
  - implicit
  - client_credentials
  - password
  - device_code
  name: OAuth2 / OpenID-Connect
  type: oauth2
- evidence: The JWT (JSON Web Token) authentication type allows you to generate a locally signed token on the fly.
  name: JWT
  type: jwt
- evidence: The JWT Profile type implements the "JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants" ( RFC 7523 ).
  name: JWT Profile (RFC 7523)
  type: other
- evidence: Select the Static value type if your authentication value changes infrequently, such as an API key. This value will be sent as-is in the HTTP Authorization header.
  header: Authorization
  location: header
  name: Static authentication values
  type: http-bearer
- evidence: The Google Service Account type allows you to access Google APIs. Simply provide a JSON key file and a scope.
  name: Google Service Account
  type: other
- evidence: The AWS Signature v4 type is a protocol for authenticating inbound API requests to AWS services.
  name: AWS Signature v4
  type: other
- evidence: To use Windows (or any other Kerberos- or NTLM-based) authentication, create a new authentication configuration with the type System credentials (Kerberos/NTLM) .
  name: Windows authentication Pro / Enterprise
  type: other
- evidence: The Login operation authentication type lets you use an existing operation , script or collection in your project to perform a login and extract credentials from the response.
  name: Operation based login
  type: other
slug: kreya-authentication
source_filename: kreya-authentication.yml
source_heading: Authentication Profile
source_url: https://kreya.app/docs/authentication/
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kreya.app/docs/authentication/\nsources:\n- https://kreya.app/docs/authentication/\n- https://kreya.app/docs/getting-started/\ndescription: Authentication schemes supported by Kreya as documented.\nschemes:\n- type: http-basic\n  name: Basic authentication\n  evidence: To add a basic authentication configuration, choose the type Basic , enter your username and password, then click Save .\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth2 / OpenID-Connect\n  evidence: To add an authentication configuration for OAuth2 or OpenID-Connect, choose the type OAuth2 / OpenID-Connect . Enter the required\n    values.\n  flows:\n  - authorization_code\n  - implicit\n  - client_credentials\n  - password\n  - device_code\n- type: jwt\n  name: JWT\n  evidence: The JWT (JSON Web Token) authentication type allows you to generate a locally signed token on the fly.\n\
  - type: other\n  name: JWT Profile (RFC 7523)\n  evidence: The JWT Profile type implements the \"JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants\" (\n    RFC 7523 ).\n- type: http-bearer\n  name: Static authentication values\n  evidence: Select the Static value type if your authentication value changes infrequently, such as an API key. This value will be sent as-is\n    in the HTTP Authorization header.\n  location: header\n  header: Authorization\n- type: other\n  name: Google Service Account\n  evidence: The Google Service Account type allows you to access Google APIs. Simply provide a JSON key file and a scope.\n- type: other\n  name: AWS Signature v4\n  evidence: The AWS Signature v4 type is a protocol for authenticating inbound API requests to AWS services.\n- type: other\n  name: Windows authentication Pro / Enterprise\n  evidence: To use Windows (or any other Kerberos- or NTLM-based) authentication, create a new authentication configuration\
  \ with the type System\n    credentials (Kerberos/NTLM) .\n- type: other\n  name: Operation based login\n  evidence: The Login operation authentication type lets you use an existing operation , script or collection in your project to perform a login\n    and extract credentials from the response.\ndocs: https://kreya.app/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/kreya/authentication/kreya-authentication.yml
summary_line: 9 schemes
tags:
- API Client
- Developer Tools
- gRPC
- REST
- GraphQL
---
