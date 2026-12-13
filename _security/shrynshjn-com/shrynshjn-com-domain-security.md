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
  domain: shrynshjn.com
  spf: true
hosts:
- cert_expires: Jan 21 08:40:49 2027 GMT
  host: shrynshjn.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aliste Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aliste Technologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aliste Technologies
provider_slug: shrynshjn-com
slug: shrynshjn-com-domain-security
source_filename: shrynshjn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shrynshjn.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:40:49 2027 GMT\n  hsts: false\ndomains:\n- domain: shrynshjn.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shrynshjn-com/security/shrynshjn-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Automation
- IoT
- Mobile
- Health
---
