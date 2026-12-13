---
api_specs:
- filename: zero-slop-ai-writing-api-openapi.yml
  format: yaml
  label: Zero Slop AI Writing API
  slug: zero-slop-ai-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zero-slop-ai/openapi/zero-slop-ai-writing-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zero-slop.ai
  spf: false
hosts:
- cert_expires: Jan 18 23:28:09 2027 GMT
  host: zero-slop.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zero Slop AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zero Slop AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Zero Slop AI
provider_slug: zero-slop-ai
slug: zero-slop-ai-domain-security
source_filename: zero-slop-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zero-slop.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:28:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zero-slop.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zero-slop-ai/security/zero-slop-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Writing Tools
- Open Source
- Text Editing
---
