---
api_specs:
- filename: everycalc-xyz-calculate-api-openapi.yml
  format: yaml
  label: EveryCalc Calculate API
  slug: everycalc-xyz-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everycalc-xyz/openapi/everycalc-xyz-calculate-api-openapi.yml
- filename: everycalc-xyz-health-api-openapi.yml
  format: yaml
  label: EveryCalc Health API
  slug: everycalc-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everycalc-xyz/openapi/everycalc-xyz-health-api-openapi.yml
- filename: everycalc-xyz-openapi-json-api-openapi.yml
  format: yaml
  label: EveryCalc Openapi.json API
  slug: everycalc-xyz-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everycalc-xyz/openapi/everycalc-xyz-openapi-json-api-openapi.yml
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
  domain: everycalc.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 10:44:47 2027 GMT
  host: everycalc.xyz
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
name: EveryCalc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EveryCalc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: EveryCalc
provider_slug: everycalc-xyz
slug: everycalc-xyz-domain-security
source_filename: everycalc-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everycalc.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:44:47 2027 GMT\n  hsts: false\ndomains:\n- domain: everycalc.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everycalc-xyz/security/everycalc-xyz-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Finance
- Calculators
- Money
- Military
- Education
---
