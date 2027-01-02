---
api_specs:
- filename: cc0-company-openapi-generated.yml
  format: yaml
  label: CC0 Company API
  slug: cc0-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cc0-company/openapi/_ae-authored/cc0-company-openapi-generated.yml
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
  dnssec_validated: true
  domain: cc0.company
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:49:49 2027 GMT
  host: cc0.company
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 07:07:34 2027 GMT
  host: app.cc0.company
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
name: CC0 Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CC0 Company, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CC0 Company
provider_slug: cc0-company
slug: cc0-company-domain-security
source_filename: cc0-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cc0.company\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:49:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.cc0.company\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:07:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cc0.company\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cc0-company/security/cc0-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Art
- Social Network
- NFT
- live auctions
- Token Launch
- AI Agents
---
