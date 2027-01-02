---
anonymous_access: false
api_key_in: []
auth_types: []
description: How people and clients authenticate to Tiles. Tiles publishes no public REST API and no API keys for it; sign-in is via WorkOS-hosted SSO, and integrations authenticate outward to each vendor.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tiles Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tiles declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tiles
provider_slug: tiles
scheme_count: 2
schemes:
- docs: https://docs.tiles.ai/security
  evidence: Configure SAML or OIDC SSO and SCIM Directory Sync from Admin → Settings so sign-in, group membership, and membership removal stay tied to your identity provider.
  name: Single sign-on (SAML or OIDC)
  note: WorkOS-hosted sign-in (signin.tiles.ai); SAML is also supported.
  type: openIdConnect
- direction: consumed
  docs: https://docs.tiles.ai/integration-setup
  evidence: The first person to connect should be a Microsoft 365 admin, who ticks "Consent on behalf of your organization".
  flows:
  - authorization_code
  - client_credentials
  name: Vendor OAuth for connected integrations (outbound)
  note: This is how Tiles authenticates TO third-party tools on a user's behalf (or with an org service connection), not an auth scheme for calling Tiles.
  type: oauth2
slug: tiles-authentication
source_filename: tiles-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tiles.ai/security
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.tiles.ai/security\nsources:\n- https://docs.tiles.ai/security\n- https://docs.tiles.ai/admin\n- https://docs.tiles.ai/integration-setup\n- https://docs.tiles.ai/quickstart.md\ndescription: How people and clients authenticate to Tiles. Tiles publishes no public\n  REST API and no API keys for it; sign-in is via WorkOS-hosted SSO, and integrations\n  authenticate outward to each vendor.\nschemes:\n- type: openIdConnect\n  name: Single sign-on (SAML or OIDC)\n  evidence: Configure SAML or OIDC SSO and SCIM Directory Sync from Admin → Settings\n    so sign-in, group membership, and membership removal stay tied to your identity\n    provider.\n  docs: https://docs.tiles.ai/security\n  note: WorkOS-hosted sign-in (signin.tiles.ai); SAML is also supported.\n- type: oauth2\n  name: Vendor OAuth for connected integrations (outbound)\n  direction: consumed\n  evidence: The first person to connect should be a Microsoft 365\
  \ admin, who ticks\n    \"Consent on behalf of your organization\".\n  flows:\n  - authorization_code\n  - client_credentials\n  docs: https://docs.tiles.ai/integration-setup\n  note: This is how Tiles authenticates TO third-party tools on a user's behalf (or\n    with an org service connection), not an auth scheme for calling Tiles.\nmcp_server_auth:\n  status: undocumented\n  note: The Tiles MCP server (off by default, enabled per org in Admin → Settings)\n    is documented for clients such as Claude Desktop, but neither its endpoint nor\n    its auth method is published; deactivated users are refused within minutes.\ndocs: https://docs.tiles.ai/security\n"
source_yaml_url: https://artifacts.apis.io/tiles/authentication/tiles-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise
- Productivity
- MCP
- Workflow Automation
---
