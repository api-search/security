---
api_specs:
- filename: corporate-bullshit-generator-api-phrases-api-openapi.yml
  format: yaml
  label: Corporate Bullshit Generator API Phrases API
  slug: corporate-bullshit-generator-api-phrases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corporate-bullshit-generator-api/openapi/corporate-bullshit-generator-api-phrases-api-openapi.yml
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
  domain: sameerkumar.website
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 14:08:12 2027 GMT
  host: corporatebs-generator.sameerkumar.website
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
name: Corporate Bullshit Generator API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corporate Bullshit Generator API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Corporate Bullshit Generator API
provider_slug: corporate-bullshit-generator-api
slug: corporate-bullshit-generator-api-domain-security
source_filename: corporate-bullshit-generator-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corporatebs-generator.sameerkumar.website\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:08:12 2027 GMT\n  hsts: false\ndomains:\n- domain: sameerkumar.website\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corporate-bullshit-generator-api/security/corporate-bullshit-generator-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Buzzwords
- Comedy
- Corporate Jargon
- Fake Data
- Free
- Generator
- JSON
- Mock Data
- Phrases
- Public APIs
- REST
- Test Data
- unauthenticated
---
