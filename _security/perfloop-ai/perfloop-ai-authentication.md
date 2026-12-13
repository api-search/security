---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Perfloop connecting to Datadog
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Perfloop AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perfloop AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Perfloop AI
provider_slug: perfloop-ai
scheme_count: 2
schemes:
- evidence: Authorize Perfloop in Datadog to read metrics and log aggregates.
  name: Datadog OAuth
  type: oauth2
- evidence: For manual setup, create dedicated API and application keys with only the required read permissions.
  how_to_obtain: Create API and application keys in Datadog with read permissions.
  name: Datadog API and application keys
  type: apiKey
slug: perfloop-ai-authentication
source_filename: perfloop-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://perfloop.ai/docs/connect/datadog
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://perfloop.ai/docs/connect/datadog\nsources:\n- https://perfloop.ai/docs/connect/datadog\n- https://perfloop.ai/docs/work/quickstart\ndescription: Authentication methods for Perfloop connecting to Datadog\nschemes:\n- type: oauth2\n  name: Datadog OAuth\n  evidence: Authorize Perfloop in Datadog to read metrics and log aggregates.\n- type: apiKey\n  name: Datadog API and application keys\n  evidence: For manual setup, create dedicated API and application keys with only the required read permissions.\n  how_to_obtain: Create API and application keys in Datadog with read permissions.\ndocs: https://perfloop.ai/docs/connect/datadog\n"
source_yaml_url: https://artifacts.apis.io/perfloop-ai/authentication/perfloop-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Code Review
- Performance
- Security
- Automation
- Company
---
