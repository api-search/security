---
api_specs:
- filename: crystalballmarkets-com-rates-api-openapi.yml
  format: yaml
  label: Crystal Ball Markets Rates API
  slug: crystalballmarkets-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crystalballmarkets-com/openapi/crystalballmarkets-com-rates-api-openapi.yml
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
  domain: crystalballmarkets.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 28 18:55:34 2027 GMT
  host: crystalballmarkets.com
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
name: Crystal Ball Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crystal Ball Markets, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crystal Ball Markets
provider_slug: crystalballmarkets-com
slug: crystalballmarkets-com-domain-security
source_filename: crystalballmarkets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crystalballmarkets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 18:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crystalballmarkets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crystalballmarkets-com/security/crystalballmarkets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Foreign Exchange
- CFDs
- Online broker
- Leveraged Trading
- Digital options
- Cryptocurrency
- Commodity Trading
---
