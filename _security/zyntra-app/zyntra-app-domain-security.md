---
api_specs:
- filename: zyntra-app-attachment-api-openapi.yml
  format: yaml
  label: Zyntra Attachment API
  slug: zyntra-app-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyntra-app/openapi/zyntra-app-attachment-api-openapi.yml
- filename: zyntra-app-email-api-openapi.yml
  format: yaml
  label: Zyntra Email API
  slug: zyntra-app-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyntra-app/openapi/zyntra-app-email-api-openapi.yml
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
  domain: zyntra.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:51:01 2027 GMT
  host: zyntra.app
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
- cert_expires: Mar  7 01:54:20 2027 GMT
  host: docs.zyntra.app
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
- cert_expires: Mar  7 01:54:20 2027 GMT
  host: api.zyntra.app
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zyntra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zyntra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Zyntra
provider_slug: zyntra-app
slug: zyntra-app-domain-security
source_filename: zyntra-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zyntra.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:51:01 2027 GMT\n  hsts: false\n- host: docs.zyntra.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:54:20 2027 GMT\n  hsts: false\n- host: api.zyntra.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:54:20 2027 GMT\n  hsts: null\ndomains:\n- domain: zyntra.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zyntra-app/security/zyntra-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email Testing
- Automated Tests
- QA
- Password Reset
- Magic Link
---
