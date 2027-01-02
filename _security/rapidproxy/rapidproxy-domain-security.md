---
api_specs:
- filename: rapidproxy-rapidproxy-rapid-terminal-uk-network-limited-api-api-openapi.yml
  format: yaml
  label: RapidProxy (RAPID TERMINAL UK NETWORK LIMITED) RapidProxy (RAPID TERMINAL UK NETWORK LIMITED) API
  slug: rapidproxy-rapidproxy-rapid-terminal-uk-network-limited-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidproxy/openapi/rapidproxy-rapidproxy-rapid-terminal-uk-network-limited-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rapidproxy.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  2 16:25:25 2027 GMT
  host: www.rapidproxy.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:36:58 2027 GMT
  host: docs.rapidproxy.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RapidProxy (RAPID TERMINAL UK NETWORK LIMITED) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RapidProxy (RAPID TERMINAL UK NETWORK LIMITED), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RapidProxy (RAPID TERMINAL UK NETWORK LIMITED)
provider_slug: rapidproxy
slug: rapidproxy-domain-security
source_filename: rapidproxy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rapidproxy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:25:25 2027 GMT\n  hsts: false\n- host: docs.rapidproxy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:36:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rapidproxy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rapidproxy/security/rapidproxy-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Proxy
- Residential
- Web Scraping
- Data Collection
---
