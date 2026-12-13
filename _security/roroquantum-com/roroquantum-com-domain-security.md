---
api_specs:
- filename: roroquantum-com-machines-api-openapi.yml
  format: yaml
  label: RoRo Quantum Machines API
  slug: roroquantum-com-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roroquantum-com/openapi/roroquantum-com-machines-api-openapi.yml
- filename: roroquantum-com-runs-api-openapi.yml
  format: yaml
  label: RoRo Quantum Runs API
  slug: roroquantum-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roroquantum-com/openapi/roroquantum-com-runs-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roroquantum.com
  spf: false
hosts:
- cert_expires: Jan  3 21:53:19 2027 GMT
  host: roroquantum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoRo Quantum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoRo Quantum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: RoRo Quantum
provider_slug: roroquantum-com
slug: roroquantum-com-domain-security
source_filename: roroquantum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roroquantum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 21:53:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roroquantum.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roroquantum-com/security/roroquantum-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum Computing
- Universities
- Developers
- on‑prem hardware
- Labs
---
