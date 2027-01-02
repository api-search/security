---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dynv6-net-records-api-openapi.yml
  format: yaml
  label: dynv6 Records API
  slug: dynv6-net-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynv6-net/openapi/dynv6-net-records-api-openapi.yml
- filename: dynv6-net-zones-api-openapi.yml
  format: yaml
  label: dynv6 Zones API
  slug: dynv6-net-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynv6-net/openapi/dynv6-net-zones-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: dynv6 Authentication
name_suffix: Authentication
oauth_flows: []
overview: dynv6 secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: dynv6
provider_slug: dynv6-net
scheme_count: 1
schemes:
- description: "To authenticate with the REST API you first need to\n[create an HTTP token](https://dynv6.com/keys/). An API key is\nrestricted to your account, i.e. you cannot edit zones and records\nof other users. You may optionally further restrict an HTTP token\nto a single zone. You can create as many keys as you wish.\n\nThen add the following header to your HTTP request:\n\n    Authorization: Bearer YOUR_TOKEN\n\n("
  name: Bearer
  scheme: bearer
  sources:
  - openapi/dynv6-net-openapi.yml
  type: http
slug: dynv6-net-authentication
source_filename: dynv6-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/dynv6-net-openapi.yml\n- https://dynv6.com/docs/apis\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  description: \"To authenticate with the REST API you first need to\\n[create an HTTP token](https://dynv6.com/keys/). An API key is\\nrestricted to your account, i.e. you cannot edit zones and records\\nof other users. You may optionally further restrict an HTTP token\\nto a single zone. You can create as many keys as you wish.\\n\\nThen add the following header to your HTTP request:\\n\\n    Authorization: Bearer YOUR_TOKEN\\n\\n(\"\n  sources:\n  - openapi/dynv6-net-openapi.yml\ndocs: https://dynv6.com/docs/apis\nother_mechanisms:\n- interface: Update API\n  mechanism: token query parameter (HTTP token for the zone)\n- interface: dyn.com Remote Access API\n  mechanism: dyndns2-style credentials at https://dynv6.com/nic/update\n- interface: SSH shell\n  mechanism: SSH public\
  \ key uploaded on the keys page, connect to api@dynv6.com\n- interface: RFC 2136 DNS Update\n  mechanism: TSIG key (hmac-sha256) generated on the keys page\ntoken_management: Tokens are created at https://dynv6.com/keys, restricted to the account and optionally to a single zone; an account may create as many as it wishes.\n"
source_yaml_url: https://artifacts.apis.io/dynv6-net/authentication/dynv6-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- DNS
- Dynamic DNS
- IPv6
- Networking
- Domains
- Infrastructure
---
