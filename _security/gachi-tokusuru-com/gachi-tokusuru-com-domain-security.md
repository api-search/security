---
api_specs:
- filename: gachi-tokusuru-com-openapi-generated.yml
  format: yaml
  label: ガチ得 API
  slug: gachi-tokusuru-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gachi-tokusuru-com/openapi/_ae-authored/gachi-tokusuru-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gachi-tokusuru.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 11:05:41 2027 GMT
  host: gachi-tokusuru.com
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
- cert_expires: Jan 28 11:23:38 2027 GMT
  host: api.gachi-tokusuru.com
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
name: ガチ得 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ガチ得, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: ガチ得
provider_slug: gachi-tokusuru-com
slug: gachi-tokusuru-com-domain-security
source_filename: gachi-tokusuru-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gachi-tokusuru.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:05:41 2027 GMT\n  hsts: false\n- host: api.gachi-tokusuru.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:23:38 2027 GMT\n  hsts: null\ndomains:\n- domain: gachi-tokusuru.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gachi-tokusuru-com/security/gachi-tokusuru-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Data
- Real Estate
- Public Data
- Japan
---
