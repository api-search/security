---
api_specs:
- filename: supercomputer-sh-openapi-generated.yml
  format: yaml
  label: Supercomputer API
  slug: supercomputer-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercomputer-sh/openapi/_ae-authored/supercomputer-sh-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: supercomputer.sh
  spf: false
hosts:
- cert_expires: Feb 23 13:53:30 2027 GMT
  host: supercomputer.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Supercomputer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supercomputer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Supercomputer
provider_slug: supercomputer-sh
slug: supercomputer-sh-domain-security
source_filename: supercomputer-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercomputer.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:53:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: supercomputer.sh\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercomputer-sh/security/supercomputer-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- GPU Compute
- AI Agents
- Business inference
---
