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
  domain: siliconalmanac.com
  spf: true
hosts:
- cert_expires: Jan 11 07:36:02 2027 GMT
  host: siliconalmanac.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Silicon Almanac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Silicon Almanac, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Silicon Almanac
provider_slug: siliconalmanac-com
slug: siliconalmanac-com-domain-security
source_filename: siliconalmanac-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siliconalmanac.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 07:36:02 2027 GMT\n  hsts: false\ndomains:\n- domain: siliconalmanac.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siliconalmanac-com/security/siliconalmanac-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Semiconductors
- Data
- Analytics
- Artificial Intelligence
- Market Research
---
