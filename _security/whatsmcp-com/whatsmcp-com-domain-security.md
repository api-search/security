---
api_specs:
- filename: whatsmcp-com-accounts-api-openapi.yml
  format: yaml
  label: WhatsMCP Accounts API
  slug: whatsmcp-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-accounts-api-openapi.yml
- filename: whatsmcp-com-chats-api-openapi.yml
  format: yaml
  label: WhatsMCP Chats API
  slug: whatsmcp-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-chats-api-openapi.yml
- filename: whatsmcp-com-contacts-api-openapi.yml
  format: yaml
  label: WhatsMCP Contacts API
  slug: whatsmcp-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-contacts-api-openapi.yml
- filename: whatsmcp-com-messages-api-openapi.yml
  format: yaml
  label: WhatsMCP Messages API
  slug: whatsmcp-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-messages-api-openapi.yml
- filename: whatsmcp-com-templates-api-openapi.yml
  format: yaml
  label: WhatsMCP Templates API
  slug: whatsmcp-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-templates-api-openapi.yml
- filename: whatsmcp-com-webhook-api-openapi.yml
  format: yaml
  label: WhatsMCP Webhook API
  slug: whatsmcp-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsmcp-com/openapi/whatsmcp-com-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whatsmcp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 01:58:22 2027 GMT
  host: whatsmcp.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 01:58:22 2027 GMT
  host: api.whatsmcp.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WhatsMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhatsMCP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WhatsMCP
provider_slug: whatsmcp-com
slug: whatsmcp-com-domain-security
source_filename: whatsmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatsmcp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:58:22 2027 GMT\n  hsts: false\n- host: api.whatsmcp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:58:22 2027 GMT\n  hsts: null\ndomains:\n- domain: whatsmcp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatsmcp-com/security/whatsmcp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- WhatsApp
- AI Agents
- SIP Trunking
- Business-API
- Messaging Integration
- Phone Systems
- Developer Tools
---
