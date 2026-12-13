---
api_specs:
- filename: sorted-fast-openapi-generated.yml
  format: yaml
  label: Sorted Technologies Inc. API
  slug: sorted-fast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-fast/openapi/_ae-authored/sorted-fast-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - a2a
      target: sorted.fast
    published: true
  dnssec: true
  domain: sorted.fast
  spf: true
hosts:
- cert_expires: Feb 19 14:39:38 2027 GMT
  host: sorted.fast
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sorted Technologies Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sorted Technologies Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Sorted Technologies Inc.
provider_slug: sorted-fast
slug: sorted-fast-domain-security
source_filename: sorted-fast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sorted.fast\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:39:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sorted.fast\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: sorted.fast\n      alpn:\n      - a2a\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sorted-fast/security/sorted-fast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Event Registration
- API Platform
- Telecommunications
- BEAM
- Dynamic Pricing
---
