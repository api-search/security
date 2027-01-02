---
api_specs:
- filename: crawlora-net-openapi-generated.yml
  format: yaml
  label: crawlora-net API
  slug: crawlora-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlora-net/openapi/_ae-authored/crawlora-net-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: crawlora.net
    published: true
  dnssec: true
  dnssec_validated: true
  domain: crawlora.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 07:18:40 2027 GMT
  host: crawlora.net
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 29 16:56:22 2027 GMT
  host: api.crawlora.net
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
name: crawlora-net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for crawlora-net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: crawlora-net
provider_slug: crawlora-net
slug: crawlora-net-domain-security
source_filename: crawlora-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crawlora.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:18:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.crawlora.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:56:22 2027 GMT\n  hsts: null\ndomains:\n- domain: crawlora.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: crawlora.net\n      alpn:\n     \
  \ - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/crawlora-net/security/crawlora-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web Scraping
- Artificial Intelligence
- Data
- MCP
---
