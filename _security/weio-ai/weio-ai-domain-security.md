---
api_specs:
- filename: weio-ai-openapi-generated.yml
  format: yaml
  label: Weio API
  slug: weio-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weio-ai/openapi/_ae-authored/weio-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: weio.ai
  spf: true
hosts:
- cert_expires: Jan  1 05:09:00 2027 GMT
  host: weio.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Weio
provider_slug: weio-ai
slug: weio-ai-domain-security
source_filename: weio-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weio.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 05:09:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weio.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weio-ai/security/weio-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Chat
- Compute Tiers
---
