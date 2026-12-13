---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spottableapp.com
  spf: false
hosts:
- cert_expires: Feb 14 19:16:54 2027 GMT
  host: spottableapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spottable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spottable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Spottable
provider_slug: spottableapp-com
slug: spottableapp-com-domain-security
source_filename: spottableapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spottableapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:16:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spottableapp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spottableapp-com/security/spottableapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Artificial Intelligence
- Alerts
- Chrome Extension
- I Phone
---
