---
api_specs:
- filename: supercut-ai-openapi-generated.yml
  format: yaml
  label: Supercut API
  slug: supercut-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercut-ai/openapi/_ae-authored/supercut-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: supercut.ai
  spf: true
hosts:
- cert_expires: Feb  8 18:44:02 2027 GMT
  host: supercut.ai
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Supercut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supercut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Supercut
provider_slug: supercut-ai
slug: supercut-ai-domain-security
source_filename: supercut-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercut.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:44:02 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: supercut.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercut-ai/security/supercut-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Screen Recording
- Business Communication
- Enterprise
- Security
---
