---
api_specs:
- filename: birdeye-so-data-openapi-generated.yml
  format: yaml
  label: Birdeye (Solana data) data API
  slug: data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdeye-so/openapi/_ae-authored/birdeye-so-data-openapi-generated.yml
- filename: birdeye-so-resources-openapi-generated.yml
  format: yaml
  label: Birdeye (Solana data) resources API
  slug: resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdeye-so/openapi/_ae-authored/birdeye-so-resources-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: birdeye.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb 12 09:37:40 2027 GMT
  host: birdeye.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 22:42:02 2027 GMT
  host: data.birdeye.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 12:51:55 2027 GMT
  host: public-api.birdeye.so
  hsts: true
  hsts_max_age: 63072000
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
name: Birdeye (Solana data) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Birdeye (Solana data), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Birdeye (Solana data)
provider_slug: birdeye-so
slug: birdeye-so-domain-security
source_filename: birdeye-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: birdeye.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:37:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: data.birdeye.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public-api.birdeye.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:51:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: birdeye.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n \
  \ mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/birdeye-so/security/birdeye-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Data
- Analytics
- Tokens
---
