---
api_specs:
- filename: patinadata-xyz-openapi-generated.yml
  format: yaml
  label: Patina API
  slug: patinadata-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patinadata-xyz/openapi/_ae-authored/patinadata-xyz-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: patinadata.xyz
  spf: true
hosts:
- cert_expires: Dec 28 05:49:38 2026 GMT
  host: patinadata.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patina, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Patina
provider_slug: patinadata-xyz
slug: patinadata-xyz-domain-security
source_filename: patinadata-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patinadata.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 05:49:38 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: patinadata.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/patinadata-xyz/security/patinadata-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Identity
- Decentralized
- Human Verification
- Open Source
---
