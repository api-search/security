---
api_specs:
- filename: x-ray-me-x402-api-openapi.yml
  format: yaml
  label: X‑RAY X402 API
  slug: x-ray-me-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x-ray-me/openapi/x-ray-me-x402-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: x-ray.me
  spf: true
hosts:
- cert_expires: Jan 30 12:43:36 2027 GMT
  host: x-ray.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: X‑RAY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for X‑RAY, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: X‑RAY
provider_slug: x-ray-me
slug: x-ray-me-domain-security
source_filename: x-ray-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x-ray.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:43:36 2027 GMT\n  hsts: false\ndomains:\n- domain: x-ray.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x-ray-me/security/x-ray-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web3
- Blockchain
- Cryptocurrency
---
