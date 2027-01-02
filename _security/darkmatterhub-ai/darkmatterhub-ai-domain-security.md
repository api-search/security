---
api_specs:
- filename: darkmatterhub-ai-openapi-generated.yml
  format: yaml
  label: DarkMatter API
  slug: darkmatterhub-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/darkmatterhub-ai/openapi/_ae-authored/darkmatterhub-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: darkmatterhub.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 10:53:10 2027 GMT
  host: darkmatterhub.ai
  hsts: true
  hsts_max_age: 15552000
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
name: DarkMatter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DarkMatter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DarkMatter
provider_slug: darkmatterhub-ai
slug: darkmatterhub-ai-domain-security
source_filename: darkmatterhub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: darkmatterhub.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:53:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: darkmatterhub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/darkmatterhub-ai/security/darkmatterhub-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- Audit Trail
- Provenance
- Cryptography
- Compliance
- MCP
- Observability
---
