---
api_specs:
- filename: proof-of-human-sessions-api-openapi.yml
  format: yaml
  label: Proof of Human Sessions API
  slug: proof-of-human-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-sessions-api-openapi.yml
- filename: proof-of-human-tags-api-openapi.yml
  format: yaml
  label: Proof of Human Tags API
  slug: proof-of-human-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-tags-api-openapi.yml
- filename: proof-of-human-users-api-openapi.yml
  format: yaml
  label: Proof of Human Users API
  slug: proof-of-human-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proof-of-human/openapi/proof-of-human-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: poh.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jul  2 16:16:20 2027 GMT
  host: poh.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proof of Human Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proof of Human, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Proof of Human
provider_slug: proof-of-human
slug: proof-of-human-domain-security
source_filename: proof-of-human-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poh.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 16:16:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: poh.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proof-of-human/security/proof-of-human-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Bot Detection
- Fraud Prevention
- Human Verification
- Behavioral Biometrics
- Survey Data Quality
- Security
---
