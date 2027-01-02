---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pluralith Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pluralith declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pluralith
provider_slug: pluralith
scheme_count: 2
schemes:
- description: Your Pluralith API key passed directly, to skip user prompt (for automation). You can find the API Key in the dashboard user settings.
  docs: https://docs.pluralith.com/docs/commands/login
  in: cli-flag-or-env
  name: Pluralith API key
  observed: The open-source CLI sends it as an Authorization Bearer header to https://api.pluralith.com/v1/auth/key/verify (github.com/Pluralith/pluralith-cli app/pkg/auth/VerifyAPIKey.go) -- read from source, not called.
  parameter: --api-key / PLURALITH_API_KEY
  type: apiKey
- description: Navigate to your Pluralith organization settings to find your Run Task Endpoint URL and Run Task HMAC Key.
  docs: https://docs.pluralith.com/docs/integrations/terraform-cloud-enterprise
  name: Terraform Cloud Run Task HMAC key
  type: hmac
slug: pluralith-authentication
source_filename: pluralith-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.pluralith.com/docs/commands/login\ndocs: https://docs.pluralith.com/docs/commands/login\nsummary: The Pluralith dashboard and API are reached through the CLI with a per-user API key found in the dashboard user settings; Terraform Cloud/Enterprise integration uses a Run Task endpoint URL plus HMAC key from organization settings. No public API reference documents the wire format.\nschemes:\n- name: Pluralith API key\n  type: apiKey\n  in: cli-flag-or-env\n  parameter: --api-key / PLURALITH_API_KEY\n  description: Your Pluralith API key passed directly, to skip user prompt (for automation). You can find the API Key in the dashboard user settings.\n  docs: https://docs.pluralith.com/docs/commands/login\n  observed: The open-source CLI sends it as an Authorization Bearer header to https://api.pluralith.com/v1/auth/key/verify (github.com/Pluralith/pluralith-cli app/pkg/auth/VerifyAPIKey.go) -- read from source, not called.\n\
  - name: Terraform Cloud Run Task HMAC key\n  type: hmac\n  description: Navigate to your Pluralith organization settings to find your Run Task Endpoint URL and Run Task HMAC Key.\n  docs: https://docs.pluralith.com/docs/integrations/terraform-cloud-enterprise\n"
source_yaml_url: https://artifacts.apis.io/pluralith/authentication/pluralith-authentication.yml
summary_line: 2 schemes
tags:
- Terraform
- Drift Detection
- Cost Management
- Compliance
- Documentation
---
