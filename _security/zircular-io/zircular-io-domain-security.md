---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zircular.io
  spf: false
hosts:
- cert_expires: Jan 28 18:44:58 2027 GMT
  host: zircular.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: źlab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for źlab, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: źlab
provider_slug: zircular-io
slug: zircular-io-domain-security
source_filename: zircular-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zircular.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:44:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zircular.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zircular-io/security/zircular-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Decision Governance
- Evidence Standards
- Energy Measurement
- Critical Materials
- Rare Earth Separation
---
