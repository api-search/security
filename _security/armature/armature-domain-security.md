---
api_specs:
- filename: armature-openapi-generated.yml
  format: yaml
  label: Armature API
  slug: armature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/armature/openapi/_ae-authored/armature-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: armature.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 09:00:48 2027 GMT
  host: www.armature.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 01:15:38 2027 GMT
  host: docs.armature.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:37:52 2027 GMT
  host: mcp.armature.tech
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
name: Armature Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Armature, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Armature
provider_slug: armature
slug: armature-domain-security
source_filename: armature-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.armature.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:00:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.armature.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 01:15:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.armature.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:37:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: armature.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/armature/security/armature-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agent Experience
- MCP
- Analytics
- Observability
- AI Agents
- Product Analytics
- Developer Tools
---
