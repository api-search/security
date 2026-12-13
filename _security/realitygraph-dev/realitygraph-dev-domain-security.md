---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: realitygraph.dev
  spf: true
hosts:
- cert_expires: Dec 29 19:37:53 2026 GMT
  host: realitygraph.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reality Graph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reality Graph, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reality Graph
provider_slug: realitygraph-dev
slug: realitygraph-dev-domain-security
source_filename: realitygraph-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realitygraph.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 19:37:53 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: realitygraph.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realitygraph-dev/security/realitygraph-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Coding
- Verification
- Context
- Beta
---
