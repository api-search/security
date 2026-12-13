---
api_specs:
- filename: usecarscout-com-market-api-openapi.yml
  format: yaml
  label: CarScout Market API
  slug: usecarscout-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-market-api-openapi.yml
- filename: usecarscout-com-mcp-api-openapi.yml
  format: yaml
  label: CarScout MCP API
  slug: usecarscout-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-mcp-api-openapi.yml
- filename: usecarscout-com-vin-api-openapi.yml
  format: yaml
  label: CarScout VIN API
  slug: usecarscout-com-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-vin-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usecarscout.com
  spf: true
hosts:
- cert_expires: Feb 23 08:43:36 2027 GMT
  host: usecarscout.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CarScout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarScout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarScout
provider_slug: usecarscout-com
slug: usecarscout-com-domain-security
source_filename: usecarscout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecarscout.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:43:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usecarscout.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usecarscout-com/security/usecarscout-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Car Scout
- Used Cars
- Market Data
- Alerts
- Automotive
---
