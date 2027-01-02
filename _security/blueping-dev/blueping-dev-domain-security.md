---
api_specs:
- filename: blueping-dev-openapi.json
  format: json
  label: Blueping API
  slug: blueping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blueping-dev/openapi/blueping-dev-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: blueping.dev
    published: true
  dnssec: true
  domain: blueping.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 17:04:53 2027 GMT
  host: blueping.dev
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
name: Blueping Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blueping, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Blueping
provider_slug: blueping-dev
slug: blueping-dev-domain-security
source_filename: blueping-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blueping.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:04:53 2027 GMT\n  hsts: null\ndomains:\n- domain: blueping.dev\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: blueping.dev\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/blueping-dev/security/blueping-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Email
- Artificial Intelligence
- Inbox
- Software-as-a-Service
---
