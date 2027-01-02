---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: obenelectric.com
  spf: true
hosts:
- cert_expires: Jan 19 00:07:57 2027 GMT
  host: www.obenelectric.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oben Electric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oben Electric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oben Electric
provider_slug: obenev
slug: obenev-domain-security
source_filename: obenev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.obenelectric.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:07:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: obenelectric.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obenev/security/obenev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Electric Motorcycles
- Battery Warranty
- Service Centers
- Charging Stations
---
