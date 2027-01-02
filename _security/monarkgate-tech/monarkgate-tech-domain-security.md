---
api_specs:
- filename: monarkgate-tech-attest-api-openapi.yml
  format: yaml
  label: MONARK Attest API
  slug: monarkgate-tech-attest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-attest-api-openapi.yml
- filename: monarkgate-tech-calibrate-api-openapi.yml
  format: yaml
  label: MONARK Calibrate API
  slug: monarkgate-tech-calibrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-calibrate-api-openapi.yml
- filename: monarkgate-tech-cascade-api-openapi.yml
  format: yaml
  label: MONARK Cascade API
  slug: monarkgate-tech-cascade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-cascade-api-openapi.yml
- filename: monarkgate-tech-gate-api-openapi.yml
  format: yaml
  label: MONARK Gate API
  slug: monarkgate-tech-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-gate-api-openapi.yml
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
  domain: monarkgate.tech
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 01:32:15 2027 GMT
  host: monarkgate.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 04:02:15 2027 GMT
  host: api.monarkgate.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MONARK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MONARK, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MONARK
provider_slug: monarkgate-tech
slug: monarkgate-tech-domain-security
source_filename: monarkgate-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monarkgate.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:32:15 2027 GMT\n  hsts: false\n- host: api.monarkgate.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:02:15 2027 GMT\n  hsts: null\ndomains:\n- domain: monarkgate.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monarkgate-tech/security/monarkgate-tech-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- DeFi
- Gatekeeping
- Platform
- Company
---
