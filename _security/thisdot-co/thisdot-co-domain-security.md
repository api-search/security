---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thisdot.co
  spf: true
hosts:
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: thisdot.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: This Dot Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for This Dot Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: This Dot Labs
provider_slug: thisdot-co
slug: thisdot-co-domain-security
source_filename: thisdot-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thisdot.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thisdot.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thisdot-co/security/thisdot-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Consulting
- Forward‑Deployed Engineering
- Business Process Automation
- Software Delivery
- AI Agents
- Executive Workshops
- AI Training
---
