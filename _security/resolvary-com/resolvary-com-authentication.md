---
anonymous_access: false
api_key_in: []
api_specs:
- filename: resolvary-com-account-api-openapi.yml
  format: yaml
  label: Resolvary Account API
  slug: resolvary-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-account-api-openapi.yml
- filename: resolvary-com-find-email-api-openapi.yml
  format: yaml
  label: Resolvary Find Email API
  slug: resolvary-com-find-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-find-email-api-openapi.yml
- filename: resolvary-com-verify-email-api-openapi.yml
  format: yaml
  label: Resolvary Verify Email API
  slug: resolvary-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-verify-email-api-openapi.yml
auth_types: []
description: Authenticate with a Header Auth credential named x-api-key containing your Resolvary API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Resolvary Authentication
name_suffix: Authentication
oauth_flows: []
overview: Resolvary declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Resolvary
provider_slug: resolvary-com
scheme_count: 1
schemes:
- evidence: Authenticate with a Header Auth credential named x-api-key
  header: x-api-key
  how_to_obtain: Create the key on the Account page of your dashboard.
  location: header
  name: x-api-key
  type: apiKey
slug: resolvary-com-authentication
source_filename: resolvary-com-authentication.yml
source_heading: Authentication Profile
source_url: https://resolvary.com/integrations/n8n/
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://resolvary.com/integrations/n8n/\nsources:\n- https://resolvary.com/integrations/n8n/\ndescription: Authenticate with a Header Auth credential named x-api-key containing your Resolvary API key.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: Authenticate with a Header Auth credential named x-api-key\n  location: header\n  header: x-api-key\n  how_to_obtain: Create the key on the Account page of your dashboard.\ndocs: https://resolvary.com/integrations/n8n/\n"
source_yaml_url: https://artifacts.apis.io/resolvary-com/authentication/resolvary-com-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Verification
- MCP
- Chrome Extension
---
