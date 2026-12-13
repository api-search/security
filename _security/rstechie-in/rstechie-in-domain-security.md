---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rstechie.in
  spf: true
hosts:
- cert_expires: Dec 11 03:45:18 2026 GMT
  host: rstechie.in
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RS-Techie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RS-Techie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RS-Techie
provider_slug: rstechie-in
slug: rstechie-in-domain-security
source_filename: rstechie-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rstechie.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 11 03:45:18 2026 GMT\n  hsts: false\ndomains:\n- domain: rstechie.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rstechie-in/security/rstechie-in-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Digital Marketing
- Artificial Intelligence
- Automation
- CRM
---
