---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: datasift.ai
  spf: true
hosts:
- cert_expires: Dec 20 06:18:26 2026 GMT
  host: www.datasift.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datasift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datasift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Datasift
provider_slug: datasift-ai
slug: datasift-ai-domain-security
source_filename: datasift-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datasift.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 20 06:18:26 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datasift.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/datasift-ai/security/datasift-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Data Platform
- Marketing
- Analytics
---
