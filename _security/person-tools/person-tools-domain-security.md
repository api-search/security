---
api_specs:
- filename: person-tools-api-openapi.json
  format: json
  label: x-hc-draft call server, version 0.1 (DRAFT) Api API
  slug: x-hc-draft-call-server-version-0-1-draft-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/person-tools/openapi/_original/person-tools-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: person.tools
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 15:52:07 2027 GMT
  host: person.tools
  hsts: true
  hsts_max_age: 31536000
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
name: person.tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for person.tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: person.tools
provider_slug: person-tools
slug: person-tools-domain-security
source_filename: person-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: person.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: person.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/person-tools/security/person-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI
- PersonalData
- Mobile
- OpenStandard
- Free
---
