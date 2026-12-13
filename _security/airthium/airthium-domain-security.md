---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: airthium.com
  spf: true
hosts:
- cert_expires: Jan 27 19:28:50 2027 GMT
  host: www.airthium.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Airthium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airthium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Airthium
provider_slug: airthium
slug: airthium-domain-security
source_filename: airthium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airthium.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:28:50 2027 GMT\n  hsts: false\ndomains:\n- domain: airthium.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airthium/security/airthium-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Heat
- Industrial
- Cleantech
---
