---
api_specs:
- filename: leadsmarts-app-openapi-generated.yml
  format: yaml
  label: LeadSmarts API
  slug: leadsmarts-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadsmarts-app/openapi/_ae-authored/leadsmarts-app-openapi-generated.yml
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
  domain: leadsmarts.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 14:13:53 2027 GMT
  host: leadsmarts.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 14:13:53 2027 GMT
  host: mcp.leadsmarts.app
  hsts: null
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
name: LeadSmarts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeadSmarts, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: LeadSmarts
provider_slug: leadsmarts-app
slug: leadsmarts-app-domain-security
source_filename: leadsmarts-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadsmarts.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:13:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.leadsmarts.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:13:53 2027 GMT\n  hsts: null\ndomains:\n- domain: leadsmarts.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leadsmarts-app/security/leadsmarts-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lead Qualification
- Artificial Intelligence
- Sales Enablement
- B2B SaaS
- Privacy
---
