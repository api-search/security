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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usecarscout.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 27 08:32:28 2027 GMT
  host: usecarscout.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 22:31:25 2027 GMT
  host: api.usecarscout.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CarScout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarScout, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarScout
provider_slug: usecarscout-com
slug: usecarscout-com-domain-security
source_filename: usecarscout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecarscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:32:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usecarscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usecarscout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usecarscout-com/security/usecarscout-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Car Scout
- Used Cars
- Market Data
- Alerts
- Automotive
---
