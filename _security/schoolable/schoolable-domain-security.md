---
api_specs:
- filename: schoolable-auth-api-openapi.yml
  format: yaml
  label: Schoolable Auth API
  slug: schoolable-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolable/openapi/schoolable-auth-api-openapi.yml
- filename: schoolable-core-api-openapi.yml
  format: yaml
  label: Schoolable Core API
  slug: schoolable-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolable/openapi/schoolable-core-api-openapi.yml
- filename: schoolable-finance-api-openapi.yml
  format: yaml
  label: Schoolable Finance API
  slug: schoolable-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schoolable/openapi/schoolable-finance-api-openapi.yml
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
  domain: schoolable.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 20:10:00 2027 GMT
  host: schoolable.co
  hsts: null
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
name: Schoolable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schoolable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Schoolable
provider_slug: schoolable
slug: schoolable-domain-security
source_filename: schoolable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schoolable.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:10:00 2027 GMT\n  hsts: null\ndomains:\n- domain: schoolable.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schoolable/security/schoolable-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- Fintech
- Payments
- Payroll
- Schools
- Wallets
- Nigeria
---
