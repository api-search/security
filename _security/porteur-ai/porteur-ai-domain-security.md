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
  domain: porteur.ai
  spf: true
hosts:
- cert_expires: Jan 11 15:14:26 2027 GMT
  host: porteur.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Porteur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Porteur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Porteur
provider_slug: porteur-ai
slug: porteur-ai-domain-security
source_filename: porteur-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: porteur.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 15:14:26 2027 GMT\n  hsts: false\ndomains:\n- domain: porteur.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/porteur-ai/security/porteur-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Analytics
- Growth
- SEO
- Software-as-a-Service
---
