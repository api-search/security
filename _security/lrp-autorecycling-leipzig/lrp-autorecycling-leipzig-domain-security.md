---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: leipzig-autoverwertung.de
  spf: false
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: leipzig-autoverwertung.de
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LRP Autorecycling Leipzig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LRP Autorecycling Leipzig, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LRP Autorecycling Leipzig
provider_slug: lrp-autorecycling-leipzig
slug: lrp-autorecycling-leipzig-domain-security
source_filename: lrp-autorecycling-leipzig-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leipzig-autoverwertung.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: leipzig-autoverwertung.de\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lrp-autorecycling-leipzig/security/lrp-autorecycling-leipzig-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Recycling
- Automotive
- Sustainability
- Germany
---
