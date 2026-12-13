---
api_specs:
- filename: thepillar-io-leases-api-openapi.yml
  format: yaml
  label: The Pillar Leases API
  slug: thepillar-io-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-leases-api-openapi.yml
- filename: thepillar-io-prices-api-openapi.yml
  format: yaml
  label: The Pillar Prices API
  slug: thepillar-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-prices-api-openapi.yml
- filename: thepillar-io-windows-api-openapi.yml
  format: yaml
  label: The Pillar Windows API
  slug: thepillar-io-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-windows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thepillar.io
  spf: true
hosts:
- cert_expires: Feb 15 19:50:47 2027 GMT
  host: thepillar.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Pillar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Pillar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Pillar
provider_slug: thepillar-io
slug: thepillar-io-domain-security
source_filename: thepillar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thepillar.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:50:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thepillar.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thepillar-io/security/thepillar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Advertising
- Marketplace
- 3D
- Browser
---
