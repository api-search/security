---
api_specs:
- filename: verifox-ai-openapi-generated.yml
  format: yaml
  label: Verifox AI API
  slug: verifox-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifox-ai/openapi/_ae-authored/verifox-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: verifox.ai
  spf: true
hosts:
- cert_expires: Feb 16 06:35:06 2027 GMT
  host: verifox.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verifox AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verifox AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Verifox AI
provider_slug: verifox-ai
slug: verifox-ai-domain-security
source_filename: verifox-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifox.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:35:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: verifox.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifox-ai/security/verifox-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- B2B SaaS
- Privacy
- Marketing
---
