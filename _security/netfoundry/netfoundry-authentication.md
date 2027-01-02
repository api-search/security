---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for MCP gateways as described in NetFoundry documentation.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NetFoundry Authentication
name_suffix: Authentication
oauth_flows: []
overview: NetFoundry declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NetFoundry
provider_slug: netfoundry
scheme_count: 1
schemes:
- evidence: Shared API keys are the path of least resistance for MCP gateway authentication.
  header: Authorization
  location: header
  name: Shared API key
  type: http-bearer
slug: netfoundry-authentication
source_filename: netfoundry-authentication.yml
source_heading: Authentication Profile
source_url: https://netfoundry.io/ai/state-of-mcp-authentication-and-authorization/
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://netfoundry.io/ai/state-of-mcp-authentication-and-authorization/\nsources:\n- https://netfoundry.io/ai/state-of-mcp-authentication-and-authorization/\n- https://netfoundry.io/cve/gitlab-cve-2024-45409-critical-saml-authentication-bypass-flaw/\n- https://netfoundry.io/quick-answers/mcp-gateway-authentication-workload-identity-vs-shared-secrets/\n- https://netfoundry.io/reachability-watch/reachability-watch-cve-kev-tracker-2026-09-04/\ndescription: Authentication methods for MCP gateways as described in NetFoundry documentation.\nschemes:\n- type: http-bearer\n  name: Shared API key\n  evidence: Shared API keys are the path of least resistance for MCP gateway authentication.\n  location: header\n  header: Authorization\ndocs: https://netfoundry.io/ai/state-of-mcp-authentication-and-authorization/\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/netfoundry/authentication/netfoundry-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Zero Trust
- Networking
- Cloud
- Security
---
