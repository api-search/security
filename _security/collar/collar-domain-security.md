---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: usecollarai.com
  spf: true
hosts:
- cert_expires: Feb  8 05:14:03 2027 GMT
  host: usecollarai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Collar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Collar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Collar
provider_slug: collar
slug: collar-domain-security
source_filename: collar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecollarai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:14:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usecollarai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/collar/security/collar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Investor Relations
- Automation
- Software-as-a-Service
---
