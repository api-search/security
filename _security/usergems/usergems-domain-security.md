---
api_specs:
- filename: usergems-accounts-api-openapi.yml
  format: yaml
  label: UserGems Accounts API
  slug: usergems-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usergems/openapi/usergems-accounts-api-openapi.yml
- filename: usergems-contacts-api-openapi.yml
  format: yaml
  label: UserGems Contacts API
  slug: usergems-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usergems/openapi/usergems-contacts-api-openapi.yml
- filename: usergems-privacy-api-openapi.yml
  format: yaml
  label: UserGems Privacy API
  slug: usergems-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usergems/openapi/usergems-privacy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usergems.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 10:30:48 2027 GMT
  host: www.usergems.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: app.usergems.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.usergems.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UserGems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UserGems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UserGems
provider_slug: usergems
slug: usergems-domain-security
source_filename: usergems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usergems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:30:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.usergems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usergems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usergems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usergems/security/usergems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Intelligence
- Outbound
- Account Based Marketing
- Champion Tracking
- Job Changes
- Buying Signals
- AI Scoring
- Sales Engagement
- CRM
- Revenue Operations
- Go-To-Market
- MCP
- AI Agents
---
