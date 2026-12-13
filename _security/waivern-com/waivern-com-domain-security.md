---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: waivern.com
  spf: false
hosts:
- cert_expires: Jan 10 11:42:41 2027 GMT
  host: waivern.com
  hsts: true
  hsts_max_age: 31104000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Waivern Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Waivern, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Waivern
provider_slug: waivern-com
slug: waivern-com-domain-security
source_filename: waivern-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waivern.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 11:42:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31104000\ndomains:\n- domain: waivern.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waivern-com/security/waivern-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Compliance
- Automation
- Startups
- GDPR
- Artificial Intelligence
---
