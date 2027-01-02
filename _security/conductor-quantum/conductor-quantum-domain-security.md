---
api_specs:
- filename: conductor-quantum-openapi-generated.yml
  format: yaml
  label: Conductor Quantum API
  slug: conductor-quantum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductor-quantum/openapi/_ae-authored/conductor-quantum-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: conductorquantum.com
  spf: true
hosts:
- cert_expires: Feb 27 09:39:49 2027 GMT
  host: www.conductorquantum.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Conductor Quantum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conductor Quantum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Conductor Quantum
provider_slug: conductor-quantum
slug: conductor-quantum-domain-security
source_filename: conductor-quantum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.conductorquantum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:39:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: conductorquantum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conductor-quantum/security/conductor-quantum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Quantum Computing
- Superintelligence
- Software Platform
- Research Tools
---
