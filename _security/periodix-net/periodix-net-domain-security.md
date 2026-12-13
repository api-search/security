---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: periodix.net
  spf: true
hosts:
- cert_expires: Jan  2 11:00:04 2027 GMT
  host: periodix.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Periodix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Periodix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Periodix
provider_slug: periodix-net
slug: periodix-net-domain-security
source_filename: periodix-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: periodix.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 11:00:04 2027 GMT\n  hsts: false\ndomains:\n- domain: periodix.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/periodix-net/security/periodix-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Sales
- Automation
- Lead Generation
- Software-as-a-Service
---
