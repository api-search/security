---
api_specs:
- filename: verifik-co-api-openapi.json
  format: json
  label: Verifik AI — x402 KYC & Verifik proxy Api API
  slug: verifik-ai-x402-kyc-verifik-proxy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifik-co/openapi/_original/verifik-co-api-openapi.json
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
  domain: verifik.co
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
- cert_expires: Feb 16 22:41:49 2027 GMT
  host: verifik.co
  hsts: true
  hsts_max_age: 300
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
- cert_expires: Feb 15 22:06:38 2027 GMT
  host: ai.verifik.co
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
name: Verifik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verifik, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Verifik
provider_slug: verifik-co
slug: verifik-co-domain-security
source_filename: verifik-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifik.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:41:49 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: ai.verifik.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:06:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: verifik.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifik-co/security/verifik-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- KYC
- AML
- Facial Recognition
---
