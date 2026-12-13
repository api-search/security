---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mailboxvalidator-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Single Email Validation API
  slug: mailboxvalidator-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-validation-api-openapi.yml
- filename: mailboxvalidator-free-email-api-openapi.yml
  format: yaml
  label: MailboxValidator Free Email Validation API
  slug: mailboxvalidator-free-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-free-email-api-openapi.yml
- filename: mailboxvalidator-disposable-email-api-openapi.yml
  format: yaml
  label: MailboxValidator Disposable Email Validation API
  slug: mailboxvalidator-disposable-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-disposable-email-api-openapi.yml
- filename: mailboxvalidator-disposable-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Disposable Email Validation API
  slug: mailboxvalidator-disposable-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-disposable-email-validation-api-openapi.yml
- filename: mailboxvalidator-free-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Free Email Validation API
  slug: mailboxvalidator-free-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-free-email-validation-api-openapi.yml
- filename: mailboxvalidator-single-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Single Email Validation API
  slug: mailboxvalidator-single-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-single-email-validation-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MailboxValidator Authentication
name_suffix: Authentication
oauth_flows: []
overview: MailboxValidator declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MailboxValidator
provider_slug: mailboxvalidator
scheme_count: 2
schemes:
- applies_to: REST APIs on api.mailboxvalidator.com
  in: query
  name: key
  type: apiKey
- applies_to: MCP server https://mcp.mailboxvalidator.com/mcp
  in: header
  name: X-API-Key
  source: https://github.com/mailboxvalidator/mcp-mailboxvalidator
  type: apiKey
slug: mailboxvalidator-authentication
source_filename: mailboxvalidator-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: searched\nsource: https://www.mailboxvalidator.com/api-single-validation\nschemes:\n  - {type: apiKey, in: query, name: key, applies_to: REST APIs on api.mailboxvalidator.com}\n  - {type: apiKey, in: header, name: X-API-Key, applies_to: MCP server https://mcp.mailboxvalidator.com/mcp, source: https://github.com/mailboxvalidator/mcp-mailboxvalidator}\nnote: The OpenAPI definitions declare the key as a required query parameter rather than a securityScheme.\n"
source_yaml_url: https://artifacts.apis.io/mailboxvalidator/authentication/mailboxvalidator-authentication.yml
summary_line: 2 schemes
tags:
- Email
- Email Verification
- Disposable Email
- Fraud Prevention
- Deliverability
- MCP
- Public APIs
---
