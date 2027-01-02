---
anonymous_access: true
api_key_in: []
auth_types:
- none
description: AsnScope exposes exactly one public JSON endpoint, GET /api/ip, which returns the caller's own exit-IP attribution record. It does not require an API key, OAuth token, basic credentials or any other authenticator. There is no account system, so no login, token-issuance or key-management surface exists to document. The sibling paths /api/lookup and /api/track are reserved for the site's own pages and reject third-party clients.
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: AsnScope Authentication
name_suffix: Authentication
oauth_flows: []
overview: AsnScope secures its APIs with none across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AsnScope
provider_slug: asnscope-com
scheme_count: 1
schemes:
- description: Unauthenticated GET. The endpoint reads the connecting IP and Cloudflare edge metadata of the request itself; no key, token or cookie is accepted or required. Attribution is published inside the response envelope rather than enforced at the edge.
  name: anonymous
  sources:
  - https://asnscope.com/en/tools
  - https://asnscope.com/en/data
  type: none
slug: asnscope-com-authentication
source_filename: asnscope-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: >-\n  https://asnscope.com/en/tools, https://asnscope.com/en/data,\n  https://asnscope.com/api/ip — the public JSON endpoint documented at\n  the tools page carries no authentication layer. The site itself states\n  \"No endpoint addresses; no subscriptions, clients, config files or\n  tutorials; No one-click connection.\" and a direct GET to /api/ip\n  returns 200 application/json without any credential.\ndescription: >-\n  AsnScope exposes exactly one public JSON endpoint, GET /api/ip, which\n  returns the caller's own exit-IP attribution record. It does not require\n  an API key, OAuth token, basic credentials or any other authenticator.\n  There is no account system, so no login, token-issuance or key-management\n  surface exists to document. The sibling paths /api/lookup and /api/track\n  are reserved for the site's own pages and reject third-party clients.\nsummary:\n  types:\n  - none\nschemes:\n- name: anonymous\n \
  \ type: none\n  description: >-\n    Unauthenticated GET. The endpoint reads the connecting IP and\n    Cloudflare edge metadata of the request itself; no key, token or\n    cookie is accepted or required. Attribution is published inside the\n    response envelope rather than enforced at the edge.\n  sources:\n  - https://asnscope.com/en/tools\n  - https://asnscope.com/en/data\ndocs: https://asnscope.com/en/tools\ndocs_notes: >-\n  The data page states terms of use for the dataset (\"you may quote,\n  republish and analyse the data freely, provided you credit AsnScope\n  with the collection time and probe settings and link back to\n  asnscope.com/data\"), and adds that \"/api/lookup and /api/track are\n  for our own pages only (/api/ip is public); no SLA is provided and\n  high-frequency scraping is not allowed.\" Attribution is a policy\n  obligation on reusers, not an authentication requirement on callers.\n"
source_yaml_url: https://artifacts.apis.io/asnscope-com/authentication/asnscope-com-authentication.yml
summary_line: none · 1 scheme
tags:
- Company
- IP Lookup
- ASN
- Network Measurement
- Proxy
- Geolocation
- Reachability
- Datacenter Detection
---
