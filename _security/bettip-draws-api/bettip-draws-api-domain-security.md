---
api_specs:
- filename: bettip-draws-api-gosloto-api-openapi.yml
  format: yaml
  label: BetTip Draws API Gosloto API
  slug: bettip-draws-api-gosloto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettip-draws-api/openapi/bettip-draws-api-gosloto-api-openapi.yml
- filename: bettip-draws-api-lotto-api-openapi.yml
  format: yaml
  label: BetTip Draws API Lotto API
  slug: bettip-draws-api-lotto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettip-draws-api/openapi/bettip-draws-api-lotto-api-openapi.yml
- filename: bettip-draws-api-uk49s-api-openapi.yml
  format: yaml
  label: BetTip Draws API Uk49s API
  slug: bettip-draws-api-uk49s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettip-draws-api/openapi/bettip-draws-api-uk49s-api-openapi.yml
- filename: bettip-draws-api-world-api-openapi.yml
  format: yaml
  label: BetTip Draws API World API
  slug: bettip-draws-api-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettip-draws-api/openapi/bettip-draws-api-world-api-openapi.yml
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
  domain: bettip.co.za
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 13:04:44 2027 GMT
  host: bettip.co.za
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
name: BetTip Draws API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetTip Draws API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BetTip Draws API
provider_slug: bettip-draws-api
slug: bettip-draws-api-domain-security
source_filename: bettip-draws-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bettip.co.za\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:04:44 2027 GMT\n  hsts: false\ndomains:\n- domain: bettip.co.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bettip-draws-api/security/bettip-draws-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Lottery results
- UK49s
- Gosloto
- SA National Lottery
- JSON
- CSV
- OpenAPI
- Sports/Betting data
- Reference Data
- Open Data
- Gambling & Betting
---
