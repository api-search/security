---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: runikapp.com
  spf: true
hosts:
- cert_expires: Feb  2 07:02:35 2027 GMT
  host: runikapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Runik AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runik AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Runik AI
provider_slug: runikapp-com
slug: runikapp-com-domain-security
source_filename: runikapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runikapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 07:02:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runikapp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runikapp-com/security/runikapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Business Management
- CRM
- ERP
- Automation
---
