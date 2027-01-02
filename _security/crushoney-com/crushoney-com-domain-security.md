---
api_specs:
- filename: crushoney-com-coaster-api-openapi.yml
  format: yaml
  label: Crushoney Coaster API
  slug: crushoney-com-coaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-coaster-api-openapi.yml
- filename: crushoney-com-drinks-api-openapi.yml
  format: yaml
  label: Crushoney Drinks API
  slug: crushoney-com-drinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-drinks-api-openapi.yml
- filename: crushoney-com-menu-api-openapi.yml
  format: yaml
  label: Crushoney Menu API
  slug: crushoney-com-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-menu-api-openapi.yml
- filename: crushoney-com-notify-api-openapi.yml
  format: yaml
  label: Crushoney Notify API
  slug: crushoney-com-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-notify-api-openapi.yml
- filename: crushoney-com-regulars-api-openapi.yml
  format: yaml
  label: Crushoney Regulars API
  slug: crushoney-com-regulars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-regulars-api-openapi.yml
- filename: crushoney-com-talk-api-openapi.yml
  format: yaml
  label: Crushoney Talk API
  slug: crushoney-com-talk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-talk-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crushoney.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 00:05:36 2027 GMT
  host: crushoney.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crushoney Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crushoney, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Crushoney
provider_slug: crushoney-com
slug: crushoney-com-domain-security
source_filename: crushoney-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crushoney.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crushoney.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crushoney-com/security/crushoney-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agents
- AI Agents
- MCP
- A2A
- x402
- Chat
- Community
- Art
---
