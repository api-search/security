---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: humance.tech
  spf: true
hosts:
- cert_expires: Jan 23 04:59:35 2027 GMT
  host: www.humance.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Humance
provider_slug: humance
slug: humance-domain-security
source_filename: humance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.humance.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:59:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: humance.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humance/security/humance-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- AI Agents
- Construction
- Construction Technology
- Document Management
- Y Combinator
---
