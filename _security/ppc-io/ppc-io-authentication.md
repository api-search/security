---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ppc-io-openapi-generated.yml
  format: yaml
  label: PPC.io API
  slug: ppc-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppc-io/openapi/_ae-authored/ppc-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Postclick API as documented on the Grok connector page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PPC.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: PPC.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PPC.io
provider_slug: ppc-io
scheme_count: 2
schemes:
- evidence: Add a header called Authorization. Its value is Bearer, a space, then your key.
  header: Authorization
  how_to_obtain: Create an API key at https://postclick.ppc.io/connections and paste it into the Authorization header as "Bearer <your key>".
  location: header
  name: API Key
  type: apiKey
- evidence: It's a remote server over Streamable HTTP with OAuth sign-in, so there's nothing to install.
  how_to_obtain: Sign in through the browser when connecting via supported AI tools; the OAuth flow uses PKCE.
  name: OAuth with PKCE
  type: oauth2
slug: ppc-io-authentication
source_filename: ppc-io-authentication.yml
source_heading: Authentication Profile
source_url: https://ppc.io/postclick/grok
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ppc.io/postclick/grok\nsources:\n- https://ppc.io/postclick/grok\ndescription: Authentication methods for Postclick API as documented on the Grok connector page.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Add a header called Authorization. Its value is Bearer, a space, then your key.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key at https://postclick.ppc.io/connections and paste it into the Authorization header as \"Bearer <your key>\".\n- type: oauth2\n  name: OAuth with PKCE\n  evidence: It's a remote server over Streamable HTTP with OAuth sign-in, so there's nothing to install.\n  how_to_obtain: Sign in through the browser when connecting via supported AI tools; the OAuth flow uses PKCE.\ndocs: https://ppc.io/postclick/grok\n"
source_yaml_url: https://artifacts.apis.io/ppc-io/authentication/ppc-io-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- PPC
- Landing Page Builder
- Agency Services
- Google Ads
---
