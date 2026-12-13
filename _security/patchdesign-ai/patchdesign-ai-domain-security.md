---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: patchdesign.ai
  spf: true
hosts:
- cert_expires: Feb 11 20:53:17 2027 GMT
  host: patchdesign.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patch Design Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patch Design, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Patch Design
provider_slug: patchdesign-ai
slug: patchdesign-ai-domain-security
source_filename: patchdesign-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patchdesign.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:53:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: patchdesign.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/patchdesign-ai/security/patchdesign-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Custom Patches
- Design Tool
- E-Commerce
---
