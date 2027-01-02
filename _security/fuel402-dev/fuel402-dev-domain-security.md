---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fuel402.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 24 03:32:39 2027 GMT
  host: fuel402.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fuel402 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fuel402, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fuel402
provider_slug: fuel402-dev
slug: fuel402-dev-domain-security
source_filename: fuel402-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fuel402.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 03:32:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fuel402.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fuel402-dev/security/fuel402-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- MCP
- Payments
- Artificial Intelligence
- USDC
---
