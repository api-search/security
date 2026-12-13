---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: graphyte.com
  spf: true
hosts:
- cert_expires: Feb  4 19:33:25 2027 GMT
  host: graphyte.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Graphyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Graphyte, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Graphyte
provider_slug: graphyte
slug: graphyte-domain-security
source_filename: graphyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: graphyte.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:33:25 2027 GMT\n  hsts: null\ndomains:\n- domain: graphyte.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graphyte/security/graphyte-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Carbon
- Sustainability
- Climate Tech
- Carbon Removal
- Agriculture
---
