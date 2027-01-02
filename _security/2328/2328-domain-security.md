---
api_specs:
- filename: 2328-openapi-generated.yml
  format: yaml
  label: 2328 API
  slug: 2328-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2328/openapi/_ae-authored/2328-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2328.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: May  5 19:02:13 2027 GMT
  host: 2328.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 19:02:13 2027 GMT
  host: api.2328.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:45:42 2027 GMT
  host: mcp.2328.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 2328 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2328, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: '2328'
provider_slug: '2328'
slug: 2328-domain-security
source_filename: 2328-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2328.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 19:02:13 2027 GMT\n  hsts: null\n- host: api.2328.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 19:02:13 2027 GMT\n  hsts: null\n- host: mcp.2328.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:45:42 2027 GMT\n  hsts: null\ndomains:\n- domain: 2328.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2328/security/2328-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- Payments
- Stablecoins
- Payouts
- Crypto Cards
---
