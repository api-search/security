---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: unlimited-svg.run
  spf: true
hosts:
- cert_expires: Mar  3 09:34:14 2027 GMT
  host: unlimited-svg.run
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unlimited-SVG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unlimited-SVG, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unlimited-SVG
provider_slug: unlimited-svg
slug: unlimited-svg-domain-security
source_filename: unlimited-svg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unlimited-svg.run\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:34:14 2027 GMT\n  hsts: false\ndomains:\n- domain: unlimited-svg.run\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unlimited-svg/security/unlimited-svg-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- vector conversion
- Design Tools
- REST API
- image tracing
- Graphic Design
- CAD
---
