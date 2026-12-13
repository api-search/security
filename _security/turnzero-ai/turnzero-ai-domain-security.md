---
api_specs:
- filename: turnzero-ai-openapi-generated.yml
  format: yaml
  label: Turn Zero API
  slug: turnzero-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turnzero-ai/openapi/_ae-authored/turnzero-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: turnzero.ai
  spf: true
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: turnzero.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Turn Zero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turn Zero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Turn Zero
provider_slug: turnzero-ai
slug: turnzero-ai-domain-security
source_filename: turnzero-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turnzero.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: turnzero.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turnzero-ai/security/turnzero-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Tools
- Issue Tracking
- AI Messaging
- Backend Hosting
- Documentation
- AI Development
---
