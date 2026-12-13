---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: replikit.ai
  spf: true
hosts:
- cert_expires: Jan 19 22:49:44 2027 GMT
  host: replikit.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RepliKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RepliKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RepliKit
provider_slug: replikit-ai
slug: replikit-ai-domain-security
source_filename: replikit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replikit.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 22:49:44 2027 GMT\n  hsts: false\ndomains:\n- domain: replikit.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replikit-ai/security/replikit-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Design
- Templates
- Figma
- Artificial Intelligence
- Branding
---
