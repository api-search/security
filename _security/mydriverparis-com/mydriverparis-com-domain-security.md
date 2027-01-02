---
api_specs:
- filename: mydriverparis-com-openapi.yml
  format: yaml
  label: MyDriverParis Booking API
  slug: mydriverparis-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydriverparis-com/openapi/mydriverparis-com-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      target: mcp-mydriverparis.mydriverparis.workers.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mydriverparis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 11:46:09 2027 GMT
  host: www.mydriverparis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 16 06:24:13 2027 GMT
  host: mcp-mydriverparis.mydriverparis.workers.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MyDriverParis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyDriverParis, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MyDriverParis
provider_slug: mydriverparis-com
slug: mydriverparis-com-domain-security
source_filename: mydriverparis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mydriverparis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp-mydriverparis.mydriverparis.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:24:13 2027 GMT\n  hsts: false\ndomains:\n- domain: mydriverparis.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp-mydriverparis.mydriverparis.workers.dev\n      alpn:\n      - mcp\n     \
  \ - h2\n    agents: []\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mydriverparis-com/security/mydriverparis-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Transportation
- Chauffeur
- Travel
- MCP
- Booking
- Paris
---
