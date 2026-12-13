---
api_specs:
- filename: zentrik-ai-openapi-generated.yml
  format: yaml
  label: Zentrik API
  slug: zentrik-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zentrik-ai/openapi/_ae-authored/zentrik-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zentrik.ai
  spf: true
hosts:
- cert_expires: Jan 22 23:34:51 2027 GMT
  host: zentrik.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zentrik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zentrik, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zentrik
provider_slug: zentrik-ai
slug: zentrik-ai-domain-security
source_filename: zentrik-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zentrik.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:34:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zentrik.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zentrik-ai/security/zentrik-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Management
- Artificial Intelligence
- B2B
- Backlog Prioritization
- Customer Evidence
---
