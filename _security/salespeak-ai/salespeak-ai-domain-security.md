---
api_specs:
- filename: salespeak-ai-openapi-generated.yml
  format: yaml
  label: Salespeak API
  slug: salespeak-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salespeak-ai/openapi/_ae-authored/salespeak-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: salespeak.ai
  spf: true
hosts:
- cert_expires: Feb  2 21:32:17 2027 GMT
  host: salespeak.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Salespeak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salespeak, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Salespeak
provider_slug: salespeak-ai
slug: salespeak-ai-domain-security
source_filename: salespeak-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salespeak.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:32:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: salespeak.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salespeak-ai/security/salespeak-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Software
- Agent interaction
- Website inbound
- GTM context
---
