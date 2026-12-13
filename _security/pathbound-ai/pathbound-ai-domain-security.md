---
api_specs:
- filename: pathbound-ai-openapi-generated.yml
  format: yaml
  label: Pathbound AI API
  slug: pathbound-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pathbound-ai/openapi/_ae-authored/pathbound-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: true
  domain: pathbound.ai
  spf: true
hosts:
- cert_expires: Dec 28 18:22:03 2026 GMT
  host: pathbound.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pathbound AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pathbound AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pathbound AI
provider_slug: pathbound-ai
slug: pathbound-ai-domain-security
source_filename: pathbound-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pathbound.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 18:22:03 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pathbound.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/pathbound-ai/security/pathbound-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity Resolution
- Customer Data Platform
- AI Integration
- CRM Integration
---
