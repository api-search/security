---
api_specs:
- filename: flashduty-openapi-generated.yml
  format: yaml
  label: Flashduty API
  slug: flashduty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashduty/openapi/_ae-authored/flashduty-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 32fc6d90dbd9116e.vercel-dns-017.com.
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: flashduty.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 04:11:33 2027 GMT
  host: flashduty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 09:33:12 2027 GMT
  host: docs.flashduty.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flashduty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flashduty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Flashduty
provider_slug: flashduty
slug: flashduty-domain-security
source_filename: flashduty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flashduty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:11:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flashduty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:33:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flashduty.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 32fc6d90dbd9116e.vercel-dns-017.com.\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/flashduty/security/flashduty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Incident Response
- Artificial Intelligence
- Monitoring
- On-Call
- Observability
- Company
---
