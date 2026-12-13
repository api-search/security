---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: agworld.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: greenbook.net
  spf: true
hosts:
- cert_expires: Feb 23 04:34:07 2027 GMT
  host: www.agworld.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: my.agworld.com
  hsts: null
  https: true
  tls_version: TLSv1.2
- cert_expires: Jun 11 03:03:35 2027 GMT
  host: greenbook.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agworld Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agworld, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agworld
provider_slug: agworld
slug: agworld-domain-security
source_filename: agworld-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agworld.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:34:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.agworld.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\n- host: greenbook.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 03:03:35 2027 GMT\n  hsts: false\ndomains:\n- domain: agworld.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n- domain: greenbook.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agworld/security/agworld-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- AgTech
- Farm Management
- Compliance
- Agronomy
- Telus
---
