---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: gxs.com.sg
  spf: true
hosts:
- cert_expires: Feb 12 03:20:02 2027 GMT
  host: gxs.com.sg
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GXS Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GXS Bank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GXS Bank
provider_slug: gxs-com
slug: gxs-com-domain-security
source_filename: gxs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gxs.com.sg\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:20:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gxs.com.sg\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gxs-com/security/gxs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Banking
- Fintech
- Digital Bank
- Singapore
- Grab
- Singtel
---
