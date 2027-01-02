---
api_specs:
- filename: interakt-co-openapi-generated.yml
  format: yaml
  label: Resulticks API
  slug: interakt-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interakt-co/openapi/_ae-authored/interakt-co-openapi-generated.yml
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
  domain: interakt.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 18:25:43 2027 GMT
  host: interakt.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.interakt.co
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Resulticks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resulticks, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Resulticks
provider_slug: interakt-co
slug: interakt-co-domain-security
source_filename: interakt-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: interakt.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 18:25:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.interakt.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: interakt.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interakt-co/security/interakt-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Marketing
- Automation
- Cloud
- Artificial Intelligence
---
