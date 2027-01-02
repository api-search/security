---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cyolo-openapi-generated.yml
  format: yaml
  label: Cyolo API
  slug: cyolo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyolo/openapi/_ae-authored/cyolo-openapi-generated.yml
auth_types: []
description: Authentication methods supported by Cyolo as documented.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Cyolo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cyolo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Cyolo
provider_slug: cyolo
scheme_count: 3
schemes:
- evidence: Basic Uses username and password authentication.
  name: Basic
  type: http-basic
- evidence: Private Key Uses key-based authentication.
  name: Private Key
  type: mtls
- evidence: 'Authorization header: A base64-encoded string for Basic authentication.'
  header: Authorization
  how_to_obtain: Create an API key in the Cyolo admin portal under Identities > API Keys, then copy the Authorization header value.
  location: header
  name: API Key
  type: apiKey
slug: cyolo-authentication
source_filename: cyolo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.cyolo.io/docs/configuring-an-application-step-4-authentication-method.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.cyolo.io/docs/configuring-an-application-step-4-authentication-method.md\nsources:\n- https://docs.cyolo.io/docs/configuring-an-application-step-4-authentication-method.md\n- https://docs.cyolo.io/docs/how-to-create-api-keys.md\n- https://docs.cyolo.io/docs/seamless-login-with-certificate-based-authentication-cba.md\n- https://docs.cyolo.io/docs/configuring-an-application-step-4-authentication-method\ndescription: Authentication methods supported by Cyolo as documented.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Basic Uses username and password authentication.\n- type: mtls\n  name: Private Key\n  evidence: Private Key Uses key-based authentication.\n- type: apiKey\n  name: API Key\n  evidence: 'Authorization header: A base64-encoded string for Basic authentication.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the\
  \ Cyolo admin portal under Identities > API Keys, then copy the Authorization header value.\ndocs: https://docs.cyolo.io/docs/configuring-an-application-step-4-authentication-method.md\n"
source_yaml_url: https://artifacts.apis.io/cyolo/authentication/cyolo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Security
- OT
- Zero Trust
- Connectivity
---
