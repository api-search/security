---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mojavehvac.com
  spf: true
hosts:
- cert_expires: Feb 19 18:33:19 2027 GMT
  host: mojavehvac.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mojave Energy Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mojave Energy Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mojave Energy Systems
provider_slug: mojave-energy-systems
slug: mojave-energy-systems-domain-security
source_filename: mojave-energy-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mojavehvac.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:33:19 2027 GMT\n  hsts: null\ndomains:\n- domain: mojavehvac.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mojave-energy-systems/security/mojave-energy-systems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- HVAC
- Dehumidification
- Industrial
- Data Center
---
