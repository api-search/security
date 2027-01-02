---
api_specs:
- filename: tradingcalc-io-primitive-api-openapi.yml
  format: yaml
  label: TradingCalc Primitive API
  slug: tradingcalc-io-primitive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-primitive-api-openapi.yml
- filename: tradingcalc-io-system-api-openapi.yml
  format: yaml
  label: TradingCalc System API
  slug: tradingcalc-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-system-api-openapi.yml
- filename: tradingcalc-io-workflow-api-openapi.yml
  format: yaml
  label: TradingCalc Workflow API
  slug: tradingcalc-io-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-workflow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradingcalc.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 07:52:27 2027 GMT
  host: tradingcalc.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 10:56:11 2027 GMT
  host: docs.tradingcalc.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TradingCalc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradingCalc, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TradingCalc
provider_slug: tradingcalc-io
slug: tradingcalc-io-domain-security
source_filename: tradingcalc-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradingcalc.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:52:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tradingcalc.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:56:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tradingcalc.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradingcalc-io/security/tradingcalc-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Calculators
- Options
- Foreign Exchange
- Cryptocurrency
---
