---
api_specs:
- filename: openscaffold-openapi-generated.yml
  format: yaml
  label: OpenScaffold Custom Source API
  slug: openscaffold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscaffold/openapi/_ae-authored/openscaffold-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openscaffold.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 23:52:12 2027 GMT
  host: openscaffold.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 02:00:36 2027 GMT
  host: docs.openscaffold.ai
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
- cert_expires: Jan 22 04:19:31 2027 GMT
  host: app.openscaffold.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenScaffold Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenScaffold, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: OpenScaffold
provider_slug: openscaffold
slug: openscaffold-domain-security
source_filename: openscaffold-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openscaffold.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:52:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.openscaffold.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:00:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.openscaffold.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 04:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openscaffold.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openscaffold/security/openscaffold-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Deployment
- AI Agents
- Customer Intelligence
- MCP
- Developer Tools
- Playbooks
- Integration
---
