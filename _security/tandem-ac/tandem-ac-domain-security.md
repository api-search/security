---
api_specs:
- filename: tandem-ac-openapi-generated.yml
  format: yaml
  label: Tandem API
  slug: tandem-ac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-ac/openapi/_ae-authored/tandem-ac-openapi-generated.yml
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
  domain: tandem.ac
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 23:49:57 2027 GMT
  host: tandem.ac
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
- cert_expires: Feb 26 11:55:47 2027 GMT
  host: docs.tandem.ac
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 23:49:57 2027 GMT
  host: test.tandem.ac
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tandem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tandem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Tandem
provider_slug: tandem-ac
slug: tandem-ac-domain-security
source_filename: tandem-ac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tandem.ac\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:49:57 2027 GMT\n  hsts: false\n- host: docs.tandem.ac\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:55:47 2027 GMT\n  hsts: false\n- host: test.tandem.ac\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:49:57 2027 GMT\n  hsts: false\ndomains:\n- domain: tandem.ac\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/tandem-ac/security/tandem-ac-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Governance
- Runtime
- Audit
- Enterprise AI
- Tool Access
---
