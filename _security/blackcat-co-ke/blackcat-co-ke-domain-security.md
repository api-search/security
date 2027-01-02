---
api_specs:
- filename: blackcat-co-ke-openapi-generated.yml
  format: yaml
  label: BlackCat Signal Commons HTTP API
  slug: signal-commons-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackcat-co-ke/openapi/_ae-authored/blackcat-co-ke-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blackcat.co.ke
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 14:42:11 2027 GMT
  host: blackcat.co.ke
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BlackCat Signal Commons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlackCat Signal Commons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BlackCat Signal Commons
provider_slug: blackcat-co-ke
slug: blackcat-co-ke-domain-security
source_filename: blackcat-co-ke-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blackcat.co.ke\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:42:11 2027 GMT\n  hsts: false\ndomains:\n- domain: blackcat.co.ke\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blackcat-co-ke/security/blackcat-co-ke-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- MCP
- AI Agents
- A2A
- Portfolio
- Kenya
- Music
---
