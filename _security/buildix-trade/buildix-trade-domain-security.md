---
api_specs:
- filename: buildix-trade-deep-view-api-openapi.yml
  format: yaml
  label: Buildix Deep View API
  slug: buildix-trade-deep-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-deep-view-api-openapi.yml
- filename: buildix-trade-funding-arb-api-openapi.yml
  format: yaml
  label: Buildix Funding Arb API
  slug: buildix-trade-funding-arb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-funding-arb-api-openapi.yml
- filename: buildix-trade-pair-api-openapi.yml
  format: yaml
  label: Buildix Pair API
  slug: buildix-trade-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-pair-api-openapi.yml
- filename: buildix-trade-screener-api-openapi.yml
  format: yaml
  label: Buildix Screener API
  slug: buildix-trade-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-screener-api-openapi.yml
- filename: buildix-trade-signals-api-openapi.yml
  format: yaml
  label: Buildix Signals API
  slug: buildix-trade-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-signals-api-openapi.yml
- filename: buildix-trade-smart-money-api-openapi.yml
  format: yaml
  label: Buildix Smart Money API
  slug: buildix-trade-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildix-trade/openapi/buildix-trade-smart-money-api-openapi.yml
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
  domain: buildix.trade
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 04:24:54 2027 GMT
  host: buildix.trade
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:41:58 2027 GMT
  host: www.buildix.trade
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Buildix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buildix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Buildix
provider_slug: buildix-trade
slug: buildix-trade-domain-security
source_filename: buildix-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildix.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:24:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.buildix.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:41:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buildix.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildix-trade/security/buildix-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Analytics
- Orderflow
- Artificial Intelligence
---
