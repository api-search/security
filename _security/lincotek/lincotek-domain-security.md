---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lincotek.com
  spf: true
hosts:
- cert_expires: Jan  8 01:09:01 2027 GMT
  host: www.lincotek.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lincotek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lincotek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lincotek
provider_slug: lincotek
slug: lincotek-domain-security
source_filename: lincotek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lincotek.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 01:09:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lincotek.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lincotek/security/lincotek-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Medical
- Aerospace
- Energy
- Industrial Coating Equipment
- 3D Printing
- Surface Solutions
---
