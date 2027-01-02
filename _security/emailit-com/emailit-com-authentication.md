---
anonymous_access: false
api_key_in: []
api_specs:
- filename: emailit-com-api-reference-openapi-generated.yml
  format: yaml
  label: Emailit API reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-api-reference-openapi-generated.yml
- filename: emailit-com-core-openapi-generated.yml
  format: yaml
  label: Emailit core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-core-openapi-generated.yml
- filename: emailit-com-inbox-openapi-generated.yml
  format: yaml
  label: 'Emailit Inbox Alpha Hosted mailboxes on your domain: webmail, mail apps, calendars and c API'
  slug: inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailit-com/openapi/_ae-authored/emailit-com-inbox-openapi-generated.yml
auth_types: []
description: Authentication methods for Emailit API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Emailit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Emailit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Emailit
provider_slug: emailit-com
scheme_count: 1
schemes:
- evidence: Every request to the Emailit API must carry a credential in the Authorization header.
  header: Authorization
  how_to_obtain: Create API keys in the dashboard under Email API › API Keys, or via the Create an API key endpoint. Keys are prefixed with secret_ and used as a Bearer token.
  location: header
  name: Bearer API key
  type: http-bearer
slug: emailit-com-authentication
source_filename: emailit-com-authentication.yml
source_heading: Authentication Profile
source_url: https://emailit.com/tools/domain-checker/
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://emailit.com/tools/domain-checker/\nsources:\n- https://emailit.com/tools/domain-checker/\n- https://emailit.com/docs/api-reference/authentication/\n- https://emailit.com/docs/api-reference/api-keys/\n- https://emailit.com/docs/api-reference/api-keys/create/\ndescription: Authentication methods for Emailit API\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: Every request to the Emailit API must carry a credential in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create API keys in the dashboard under Email API › API Keys, or via the Create an API key endpoint. Keys are prefixed with secret_\n    and used as a Bearer token.\nnote: OAuth authentication is not described on the referenced pages.\ndocs: https://emailit.com/tools/domain-checker/\n"
source_yaml_url: https://artifacts.apis.io/emailit-com/authentication/emailit-com-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Email Service
- SMTP
- Marketing
---
