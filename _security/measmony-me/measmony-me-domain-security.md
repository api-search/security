---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents:
    - alpn:
      - h2
      - h3
      target: simlab.measmony.me
    checked: '2026-12-04'
    index:
    - alpn:
      - h2
      - h3
      target: simlab.measmony.me
    published: true
  dnssec: true
  domain: measmony.me
  spf: true
hosts:
- cert_expires: Jan 13 14:16:39 2027 GMT
  host: alpha.measmony.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alpha Sim Lab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alpha Sim Lab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Alpha Sim Lab
provider_slug: measmony-me
slug: measmony-me-domain-security
source_filename: measmony-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpha.measmony.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 14:16:39 2027 GMT\n  hsts: false\ndomains:\n- domain: measmony.me\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-04'\n    published: true\n    index:\n    - target: simlab.measmony.me\n      alpn:\n      - h2\n      - h3\n    agents:\n    - target: simlab.measmony.me\n      alpn:\n      - h2\n      - h3\n"
source_yaml_url: https://artifacts.apis.io/measmony-me/security/measmony-me-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Trading
- Risk Management
- Fintech
- Pre-Trade
---
