---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: diffusion.studio
  spf: false
hosts:
- cert_expires: Jan 30 11:30:23 2027 GMT
  host: diffusion.studio
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Diffusion Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diffusion Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Diffusion Studio
provider_slug: diffusion-studio
slug: diffusion-studio-domain-security
source_filename: diffusion-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diffusion.studio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:30:23 2027 GMT\n  hsts: false\ndomains:\n- domain: diffusion.studio\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diffusion-studio/security/diffusion-studio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Video Editing
- AI Agents
- Generative Media
- Open Source
- TypeScript
- Developer Tools
---
