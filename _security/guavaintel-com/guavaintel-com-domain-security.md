---
api_specs:
- filename: guavaintel-com-openapi-generated.yml
  format: yaml
  label: Guava Wallet Intelligence API
  slug: guavaintel-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guavaintel-com/openapi/_ae-authored/guavaintel-com-openapi-generated.yml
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
  domain: guavaintel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 02:48:13 2027 GMT
  host: guavaintel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 05:29:35 2027 GMT
  host: www.guavaintel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:11:27 2027 GMT
  host: api.guavaintel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Guava Wallet Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guava Wallet Intelligence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Guava Wallet Intelligence
provider_slug: guavaintel-com
slug: guavaintel-com-domain-security
source_filename: guavaintel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: guavaintel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:48:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.guavaintel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:29:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.guavaintel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:11:27 2027 GMT\n  hsts: null\ndomains:\n- domain: guavaintel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guavaintel-com/security/guavaintel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- DeFi
- Security
- Analytics
- Wallets
---
