---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kobalt-io-openapi.yml
  format: yaml
  label: Kobalt.io WordPress REST API
  slug: kobalt-io-wordpress-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobalt-io/openapi/kobalt-io-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kobalt.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kobalt.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kobalt.io
provider_slug: kobalt-io
scheme_count: 1
schemes:
- description: WordPress Application Passwords (WordPress 5.6+, over HTTPS), per-agent and individually revocable.
  header: 'Authorization: Basic base64(username:application_password)'
  in_spec: false
  name: applicationPassword
  provisioning: Site owner creates a dedicated WordPress user with the lowest role needed; Users -> Profile -> Application Passwords -> Add New; the generated password is shown once.
  scheme: basic
  source: https://kobalt.io/.well-known/auth.md
  type: http
slug: kobalt-io-authentication
source_filename: kobalt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://kobalt.io/.well-known/auth.md\ndocs: https://kobalt.io/.well-known/auth.md\nsummary: >-\n  The published OpenAPI (https://kobalt.io/openapi.json) declares no securitySchemes; its five operations are\n  public reads of WordPress content. The provider's auth.md documents WordPress Application Passwords sent as\n  HTTP Basic authentication for credentialed access, granting exactly the capabilities of the WordPress user\n  the password belongs to. No OAuth and no scopes are documented (\"There is no separate Elementor role or scope\n  to assign\"). Discovery documents and Markdown page variants are public and require no credentials.\nschemes:\n- name: applicationPassword\n  type: http\n  scheme: basic\n  description: WordPress Application Passwords (WordPress 5.6+, over HTTPS), per-agent and individually revocable.\n  header: 'Authorization: Basic base64(username:application_password)'\n  provisioning: >-\n    Site owner\
  \ creates a dedicated WordPress user with the lowest role needed; Users -> Profile -> Application\n    Passwords -> Add New; the generated password is shown once.\n  in_spec: false\n  source: https://kobalt.io/.well-known/auth.md\n"
source_yaml_url: https://artifacts.apis.io/kobalt-io/authentication/kobalt-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cybersecurity
- Compliance
- SOC 2
- GRC
- vCISO
- Penetration Testing
- Managed Security Services
---
