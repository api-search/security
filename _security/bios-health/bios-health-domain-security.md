---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bios.health
  spf: false
hosts:
- cert_expires: Jan  2 17:35:33 2027 GMT
  host: www.bios.health
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BIOS Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BIOS Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BIOS Health
provider_slug: bios-health
slug: bios-health-domain-security
source_filename: bios-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bios.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 17:35:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: bios.health\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bios-health/security/bios-health-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Neural Engineering
- Artificial Intelligence
- Digital Health
- Precision Medicine
---
