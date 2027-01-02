---
api_specs:
- filename: bauplan-bauplanlabs-api-openapi.yml
  format: yaml
  label: Bauplan Bauplanlabs API
  slug: bauplan-bauplanlabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bauplan/openapi/bauplan-bauplanlabs-api-openapi.yml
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
  domain: bauplanlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 09:59:13 2027 GMT
  host: bauplanlabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: docs.bauplanlabs.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Bauplan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bauplan, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bauplan
provider_slug: bauplan
slug: bauplan-domain-security
source_filename: bauplan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bauplanlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 09:59:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bauplanlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: bauplanlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bauplan/security/bauplan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Engineering
- AI Agents
- Serverless Platform
- Data Pipeline
- Data Integration
- Isolation and Rollback
---
