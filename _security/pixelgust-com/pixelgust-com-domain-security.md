---
api_specs:
- filename: pixelgust-com-public-api-v1-api-openapi.yml
  format: yaml
  label: PixelGust Public API v1 API
  slug: pixelgust-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-public-api-v1-api-openapi.yml
- filename: pixelgust-com-soil-api-openapi.yml
  format: yaml
  label: PixelGust Soil API
  slug: pixelgust-com-soil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-soil-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pixelgust.com
  spf: true
hosts:
- cert_expires: Jan 25 19:18:19 2027 GMT
  host: pixelgust.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PixelGust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PixelGust, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PixelGust
provider_slug: pixelgust-com
slug: pixelgust-com-domain-security
source_filename: pixelgust-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixelgust.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:18:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pixelgust.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixelgust-com/security/pixelgust-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weather
- Climate
- Environmental Data
- MCP
---
