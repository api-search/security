---
api_specs:
- filename: exactlane-dev-api-openapi.json
  format: json
  label: Exactlane Preflight Phase 0A Api API
  slug: exactlane-preflight-phase-0a-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exactlane-dev/openapi/_original/exactlane-dev-api-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exactlane.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 14:46:32 2027 GMT
  host: exactlane.dev
  hsts: true
  hsts_max_age: 2592000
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
name: Exactlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exactlane, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Exactlane
provider_slug: exactlane-dev
slug: exactlane-dev-domain-security
source_filename: exactlane-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exactlane.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:46:32 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: exactlane.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exactlane-dev/security/exactlane-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- MCP
- Compatibility
- Fixes
- Services
- Developer Tools
---
