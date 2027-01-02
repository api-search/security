---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: atum.works
  spf: true
hosts:
- cert_expires: Feb 18 04:02:03 2027 GMT
  host: atum.works
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Atum Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atum Works, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Atum Works
provider_slug: atum-works
slug: atum-works-domain-security
source_filename: atum-works-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atum.works\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:02:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: atum.works\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atum-works/security/atum-works-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Manufacturing
- Nanomanufacturing
- 3D Lithography
- Hardware
- Semiconductors
- Y Combinator
---
