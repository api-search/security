---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: assora.ai
  spf: true
hosts:
- cert_expires: Feb 21 10:58:48 2027 GMT
  host: assora.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Assora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Assora
provider_slug: assora
slug: assora-domain-security
source_filename: assora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assora.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:58:48 2027 GMT\n  hsts: false\ndomains:\n- domain: assora.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assora/security/assora-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Retail
- Pricing
- Assortment Planning
- E-Commerce
- Product Data
---
