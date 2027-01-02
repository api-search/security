---
api_specs:
- filename: slashkeys-com-all-time-lows-api-openapi.yml
  format: yaml
  label: SlashKeys All Time Lows API
  slug: slashkeys-com-all-time-lows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-all-time-lows-api-openapi.yml
- filename: slashkeys-com-deals-api-openapi.yml
  format: yaml
  label: SlashKeys Deals API
  slug: slashkeys-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-deals-api-openapi.yml
- filename: slashkeys-com-free-games-api-openapi.yml
  format: yaml
  label: SlashKeys Free Games API
  slug: slashkeys-com-free-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-free-games-api-openapi.yml
- filename: slashkeys-com-games-api-openapi.yml
  format: yaml
  label: SlashKeys Games API
  slug: slashkeys-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-games-api-openapi.yml
- filename: slashkeys-com-search-api-openapi.yml
  format: yaml
  label: SlashKeys Search API
  slug: slashkeys-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slashkeys.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 06:25:16 2027 GMT
  host: slashkeys.com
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
name: SlashKeys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlashKeys, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SlashKeys
provider_slug: slashkeys-com
slug: slashkeys-com-domain-security
source_filename: slashkeys-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slashkeys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:25:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: slashkeys.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slashkeys-com/security/slashkeys-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Price Comparison
- Digital Keys
---
