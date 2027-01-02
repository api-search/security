---
api_specs:
- filename: fxcalc-exchange-api-openapi.yml
  format: yaml
  label: fxCalc Exchange API
  slug: fxcalc-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-exchange-api-openapi.yml
- filename: fxcalc-health-api-openapi.yml
  format: yaml
  label: fxCalc Health API
  slug: fxcalc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-health-api-openapi.yml
- filename: fxcalc-quote-api-openapi.yml
  format: yaml
  label: fxCalc Quote API
  slug: fxcalc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-quote-api-openapi.yml
- filename: fxcalc-symbol-api-openapi.yml
  format: yaml
  label: fxCalc Symbol API
  slug: fxcalc-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-symbol-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fxcalc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 05:24:58 2027 GMT
  host: fxcalc.com
  hsts: false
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
- cert_expires: Jan 31 23:11:30 2027 GMT
  host: api.fxcalc.com
  hsts: null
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
name: fxCalc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fxCalc, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: fxCalc
provider_slug: fxcalc
slug: fxcalc-domain-security
source_filename: fxcalc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fxcalc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:24:58 2027 GMT\n  hsts: false\n- host: api.fxcalc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:11:30 2027 GMT\n  hsts: null\ndomains:\n- domain: fxcalc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fxcalc/security/fxcalc-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Currency
- Data
- Conversion
---
