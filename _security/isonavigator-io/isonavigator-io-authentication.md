---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: ISO Navigator Authentication
name_suffix: Authentication
oauth_flows: []
overview: ISO Navigator declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ISO Navigator
provider_slug: isonavigator-io
scheme_count: 1
schemes:
- description: 'Open access: the MCP endpoint takes no credentials. Verified by an anonymous initialize and tools/list returning HTTP 200 on 2026-12-25; /.well-known/oauth-protected-resource on mcp.isonavigator.io returns 404.'
  type: none
slug: isonavigator-io-authentication
source_filename: isonavigator-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.isonavigator.io/iso20022/mcp\n- https://raw.githubusercontent.com/kreativeManish/iso20022-navigator-mcp/main/README.md\nschemes:\n- type: none\n  description: 'Open access: the MCP endpoint takes no credentials. Verified by an anonymous initialize and tools/list returning\n    HTTP 200 on 2026-12-25; /.well-known/oauth-protected-resource on mcp.isonavigator.io returns 404.'\nsummary: No authentication. The SKILL.md published by the provider states the endpoint is \"open access, no authentication\".\ndocs: https://www.isonavigator.io/iso20022/mcp\n"
source_yaml_url: https://artifacts.apis.io/isonavigator-io/authentication/isonavigator-io-authentication.yml
summary_line: 1 scheme
tags:
- ISO 20022
- Financial Messaging
- Payments
- Standards
- Reference Data
- MCP
- Banking
- Code Sets
---
