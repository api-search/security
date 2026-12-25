---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PitchSpark Authentication
name_suffix: Authentication
oauth_flows: []
overview: PitchSpark declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: PitchSpark
provider_slug: pitchspark-io
scheme_count: 4
schemes:
- alt_header: X-API-Key
  description: 'Optional investor API key, prefix psk_, issued to signed-in PitchSpark investor accounts. Sent as "Authorization: Bearer psk_..." or "X-API-Key: psk_...". A key sent in the URL is rejected with UNAUTHORIZED. "At launch a key is optional. Calls without a key still work at the anonymous tier. A key may become required later."'
  key_prefix: psk_
  name: psk-api-key
  optional: true
  scheme: bearer
  type: http
- description: Founder submit token, prefix pss_, generated in PitchSpark Settings (Submit tokens). Works only for pitchspark_submit_pitch_v1 and only creates drafts; expires 30 days after creation and can be revoked in Settings. A pss_ token sent to any other tool returns UNAUTHORIZED.
  expires: 30 days
  key_prefix: pss_
  name: pss-submit-token
  scheme: bearer
  type: http
- description: OAuth 2.1 resource server (RFC 9728 protected resource metadata); tokens come from an external authorization server; PKCE S256 required; RFC 8707 resource parameter https://pitchspark.io/api/functions/pitchsparkMcp. The token's verified email must match an existing PitchSpark account and that account's plan sets the tier. Docs say OAuth is live only when the metadata lists authorization_servers.
  name: oauth2
  observed: GET of the protected resource metadata returned 200 application/json on 2026-12-25 listing one authorization server (Auth0), so OAuth is configured.
  observed_authorization_servers:
  - https://dev-meyysvovokhis1cy.us.auth0.com/
  pkce: S256
  protected_resource_metadata: https://pitchspark.io/api/functions/pitchsparkMcp?oauth-protected-resource
  scopes:
  - pitches:read
  - pitches:submit
  - intros:write
  - watchlist:write
  - searches:write
  type: oauth2
- description: health, initialize and tools/list need no auth; search and get_pitch work anonymously at the anonymous tier, counted per MCP session, X-PitchSpark-Anon-Id header, or IP address.
  name: anonymous
  type: none
slug: pitchspark-io-authentication
source_filename: pitchspark-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pitchspark.io/llms-full.txt\ndocs: https://pitchspark.io/llms-full.txt\nschemes:\n- name: psk-api-key\n  type: http\n  scheme: bearer\n  description: 'Optional investor API key, prefix psk_, issued to signed-in PitchSpark investor accounts. Sent as \"Authorization: Bearer psk_...\" or \"X-API-Key: psk_...\". A key sent in the URL is rejected with UNAUTHORIZED. \"At launch a key is optional. Calls without a key still work at the anonymous tier. A key may become required later.\"'\n  key_prefix: psk_\n  alt_header: X-API-Key\n  optional: true\n- name: pss-submit-token\n  type: http\n  scheme: bearer\n  description: Founder submit token, prefix pss_, generated in PitchSpark Settings (Submit tokens). Works only for pitchspark_submit_pitch_v1 and only creates drafts; expires 30 days after creation and can be revoked in Settings. A pss_ token sent to any other tool returns UNAUTHORIZED.\n  key_prefix: pss_\n  expires: 30\
  \ days\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 resource server (RFC 9728 protected resource metadata); tokens come from an external authorization server; PKCE S256 required; RFC 8707 resource parameter https://pitchspark.io/api/functions/pitchsparkMcp. The token's verified email must match an existing PitchSpark account and that account's plan sets the tier. Docs say OAuth is live only when the metadata lists authorization_servers.\n  protected_resource_metadata: 'https://pitchspark.io/api/functions/pitchsparkMcp?oauth-protected-resource'\n  observed_authorization_servers:\n  - https://dev-meyysvovokhis1cy.us.auth0.com/\n  observed: GET of the protected resource metadata returned 200 application/json on 2026-12-25 listing one authorization server (Auth0), so OAuth is configured.\n  pkce: S256\n  scopes: [pitches:read, pitches:submit, intros:write, watchlist:write, searches:write]\n- name: anonymous\n  type: none\n  description: health, initialize and tools/list need no\
  \ auth; search and get_pitch work anonymously at the anonymous tier, counted per MCP session, X-PitchSpark-Anon-Id header, or IP address.\nunauthenticated_challenge: 'While OAuth is configured, a protected tool called without a credential returns HTTP 401 with WWW-Authenticate: Bearer resource_metadata=\"<metadata URL>\", scope=\"<scope>\"; a token without the needed scope gets HTTP 403.'\n"
source_yaml_url: https://artifacts.apis.io/pitchspark-io/authentication/pitchspark-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Startups
- Venture Capital
- Deal Flow
- Pitch Decks
- Fundraising
- Investors
- MCP
- Artificial Intelligence
---
