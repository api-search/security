---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: zoxron.com
  spf: true
hosts:
- cert_expires: Feb  3 22:53:40 2027 GMT
  host: zoxron.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zoxron Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoxron, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Zoxron
provider_slug: zoxron-com
slug: zoxron-com-domain-security
source_filename: zoxron-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zoxron.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 22:53:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zoxron.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoxron-com/security/zoxron-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Technology
- ERP
- Automation
- Artificial Intelligence
- Odoo
---
