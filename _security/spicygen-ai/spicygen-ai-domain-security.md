---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spicygen.ai
  spf: true
hosts:
- cert_expires: Jan  7 12:24:30 2027 GMT
  host: spicygen.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpicyGen AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpicyGen AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SpicyGen AI
provider_slug: spicygen-ai
slug: spicygen-ai-domain-security
source_filename: spicygen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spicygen.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 12:24:30 2027 GMT\n  hsts: null\ndomains:\n- domain: spicygen.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spicygen-ai/security/spicygen-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Adult Content
- Image Generation
- Video Generation
---
