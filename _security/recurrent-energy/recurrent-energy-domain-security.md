---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: recurrentenergy.com
  spf: true
hosts:
- cert_expires: Feb 11 18:51:00 2027 GMT
  host: recurrentenergy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Recurrent Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recurrent Energy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Recurrent Energy
provider_slug: recurrent-energy
slug: recurrent-energy-domain-security
source_filename: recurrent-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recurrentenergy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:51:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: recurrentenergy.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recurrent-energy/security/recurrent-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Solar
- Energy Storage
- Renewables
- Utility Scale
---
