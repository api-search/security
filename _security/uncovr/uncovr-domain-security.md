---
api_specs:
- filename: uncovr-inference-v3-backwards-compatible-api-openapi.yml
  format: yaml
  label: Uncovr Inference (V3, Backwards Compatible) API
  slug: uncovr-inference-v3-backwards-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uncovr/openapi/uncovr-inference-v3-backwards-compatible-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: uncovr.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 13:04:07 2027 GMT
  host: www.uncovr.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 22:11:33 2027 GMT
  host: api.uncovr.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Uncovr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uncovr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Uncovr
provider_slug: uncovr
slug: uncovr-domain-security
source_filename: uncovr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uncovr.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:04:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.uncovr.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:11:33 2027 GMT\n  hsts: null\ndomains:\n- domain: uncovr.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uncovr/security/uncovr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Surgery
- Artificial Intelligence
- Computer Vision
- Medical Documentation
- Medical Billing
- Clinical Intelligence
---
