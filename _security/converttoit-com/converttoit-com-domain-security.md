---
api_specs:
- filename: converttoit-com-formats-api-openapi.yml
  format: yaml
  label: Convert To It Formats API
  slug: converttoit-com-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converttoit-com/openapi/converttoit-com-formats-api-openapi.yml
- filename: converttoit-com-handlers-api-openapi.yml
  format: yaml
  label: Convert To It Handlers API
  slug: converttoit-com-handlers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converttoit-com/openapi/converttoit-com-handlers-api-openapi.yml
- filename: converttoit-com-status-api-openapi.yml
  format: yaml
  label: Convert To It Status API
  slug: converttoit-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converttoit-com/openapi/converttoit-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: converttoit.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: converttoit.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 12:50:27 2027 GMT
  host: converttoit.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Convert To It Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Convert To It, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Convert To It
provider_slug: converttoit-com
slug: converttoit-com-domain-security
source_filename: converttoit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: converttoit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 12:50:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: converttoit.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: converttoit.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/converttoit-com/security/converttoit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- File Conversion
- Media Conversion
- Documents
- Image
- Video
- Audio
- WebAssembly
- MCP
---
