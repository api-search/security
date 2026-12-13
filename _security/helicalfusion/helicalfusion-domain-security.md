---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: helicalfusion.com
  spf: true
hosts:
- cert_expires: Dec 29 05:49:33 2026 GMT
  host: www.helicalfusion.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Helicalfusion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helicalfusion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Helicalfusion
provider_slug: helicalfusion
slug: helicalfusion-domain-security
source_filename: helicalfusion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.helicalfusion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 05:49:33 2026 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: helicalfusion.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helicalfusion/security/helicalfusion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Clean Energy
- Energy Technology
- Deep Tech
- Startups
---
