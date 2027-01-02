---
api_specs:
- filename: rowy-openapi.yml
  format: yaml
  label: Rowy Webhooks
  slug: rowy-webhooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowy/openapi/_original/rowy-openapi.yml
- filename: rowy-openapi.yml
  format: yaml
  label: Rowy Run / Cloud Functions
  slug: rowy-run-cloud-functions
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowy/openapi/_original/rowy-openapi.yml
- filename: rowy-openapi.yml
  format: yaml
  label: Rowy Firestore Data
  slug: rowy-firestore-data
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowy/openapi/_original/rowy-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: rowy.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 17:31:07 2027 GMT
  host: www.rowy.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:00:59 2027 GMT
  host: docs.rowy.io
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
name: Rowy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rowy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Rowy
provider_slug: rowy
slug: rowy-domain-security
source_filename: rowy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rowy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:31:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rowy.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rowy.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rowy/security/rowy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Low-Code
- Backend
- Firestore
- Firebase
- Webhook
- Cloud Functions
---
