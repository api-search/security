---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Archon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Archon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Archon
provider_slug: archon
scheme_count: 2
schemes:
- description: After successfully logging in, users will be provided a session cookie that uniquely identifies them.
  in: cookie
  name: Archon Boundary session cookie
  type: apiKey
- description: HTTP requests associated with a session will have an X-Session-ID header that can be used to get information about a session from the Engine.
  header: X-Session-ID
  in: header
  name: X-Session-ID
  note: Injected by the Archon Boundary for the customer's application; not a credential a client sends to an Archon API.
  type: apiKey
slug: archon-authentication
source_filename: archon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://archon.inc/docs/Technical%20Details/Authentication\ndocs: https://archon.inc/docs/Technical%20Details/Authentication\nsummary: Archon is an SDK plus a runtime boundary, not a hosted HTTP API with keys. The Archon Boundary authenticates all incoming traffic before it reaches the customer's application; unauthenticated users are forwarded to a login page and receive a session cookie. The application identifies the session via the X-Session-ID header and SDK helpers (getSessionFromReq, getSession). Service accounts can only authenticate from within the environment. No API key, OAuth or token scheme for calling Archon itself is documented.\nschemes:\n- name: Archon Boundary session cookie\n  type: apiKey\n  in: cookie\n  description: After successfully logging in, users will be provided a session cookie that uniquely identifies them.\n- name: X-Session-ID\n  type: apiKey\n  in: header\n  header: X-Session-ID\n  description:\
  \ HTTP requests associated with a session will have an X-Session-ID header that can be used to get information about a session from the Engine.\n  note: Injected by the Archon Boundary for the customer's application; not a credential a client sends to an Archon API.\nuser_sources: [archon, your_org, client, service]\nlogout: /.archon/authenticate/logout\n"
source_yaml_url: https://artifacts.apis.io/archon/authentication/archon-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Compliance
- FedRAMP
- GovTech
- Cybersecurity
- Government
- SDK
---
