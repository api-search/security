---
api_specs:
- filename: aiconduit-app-openapi-generated.yml
  format: yaml
  label: Conduit API
  slug: aiconduit-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiconduit-app/openapi/_ae-authored/aiconduit-app-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aiconduit.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 05:19:01 2027 GMT
  host: aiconduit.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:54:28 2027 GMT
  host: mcp.aiconduit.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Conduit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conduit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Conduit
provider_slug: aiconduit-app
slug: aiconduit-app-domain-security
source_filename: aiconduit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiconduit.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:19:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.aiconduit.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:54:28 2027 GMT\n  hsts: null\ndomains:\n- domain: aiconduit.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiconduit-app/security/aiconduit-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Procurement
- B2B
- Automation
- Marketplace
- Artificial Intelligence
---
