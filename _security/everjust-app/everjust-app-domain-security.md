---
api_specs:
- filename: everjust-app-openapi-generated.yml
  format: yaml
  label: EVERJUST.APP API
  slug: everjust-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everjust-app/openapi/_ae-authored/everjust-app-openapi-generated.yml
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
  domain: everjust.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 29 18:31:11 2026 GMT
  host: everjust.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 29 18:31:11 2026 GMT
  host: acme.everjust.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EVERJUST.APP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EVERJUST.APP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: EVERJUST.APP
provider_slug: everjust-app
slug: everjust-app-domain-security
source_filename: everjust-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everjust.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 18:31:11 2026 GMT\n  hsts: null\n- host: acme.everjust.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 18:31:11 2026 GMT\n  hsts: null\ndomains:\n- domain: everjust.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everjust-app/security/everjust-app-domain-security.yml
summary_line: TLSv1.3
tags:
- CRM
- Invoicing
- Project
- Payroll
- Workspace
---
