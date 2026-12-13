---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for agents uses a Bearer token prefixed with aff_agent_ sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Syndicate Links Authentication
name_suffix: Authentication
oauth_flows: []
overview: Syndicate Links declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Syndicate Links
provider_slug: syndicatelinks-co
scheme_count: 1
schemes:
- evidence: 'Header:

    Authorization: Bearer aff_agent_...'
  header: Authorization
  how_to_obtain: Request an aff_agent_ key via POST /affiliate/register with type=agent
  location: header
  name: Bearer
  scopes:
  - merchant:*
  - affiliate:*
  - agent:*
  type: http-bearer
slug: syndicatelinks-co-authentication
source_filename: syndicatelinks-co-authentication.yml
source_heading: Authentication Profile
source_url: https://syndicatelinks.co/docs/agent-integration/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://syndicatelinks.co/docs/agent-integration/\nsources:\n- https://syndicatelinks.co/docs/agent-integration/\n- https://syndicatelinks.co/docs/signed-attribution-tokens/\n- https://syndicatelinks.co/docs/agent-attribution-spec/\n- https://syndicatelinks.co/docs/getting-started/\ndescription: Authentication for agents uses a Bearer token prefixed with aff_agent_ sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Header:\n\n    Authorization: Bearer aff_agent_...'\n  location: header\n  header: Authorization\n  scopes:\n  - merchant:*\n  - affiliate:*\n  - agent:*\n  how_to_obtain: Request an aff_agent_ key via POST /affiliate/register with type=agent\ndocs: https://syndicatelinks.co/docs/agent-integration/\n"
source_yaml_url: https://artifacts.apis.io/syndicatelinks-co/authentication/syndicatelinks-co-authentication.yml
summary_line: 1 scheme
tags:
- Affiliates
- Payments
- Agent Economy
- Commerce
---
