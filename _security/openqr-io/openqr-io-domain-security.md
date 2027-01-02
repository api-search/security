---
api_specs:
- filename: openqr-io-files-api-openapi.yml
  format: yaml
  label: OpenQR.io Files API
  slug: openqr-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-files-api-openapi.yml
- filename: openqr-io-folders-api-openapi.yml
  format: yaml
  label: OpenQR.io Folders API
  slug: openqr-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-folders-api-openapi.yml
- filename: openqr-io-qr-codes-api-openapi.yml
  format: yaml
  label: OpenQR.io QR Codes API
  slug: openqr-io-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-qr-codes-api-openapi.yml
- filename: openqr-io-users-api-openapi.yml
  format: yaml
  label: OpenQR.io Users API
  slug: openqr-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openqr.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  4 21:17:59 2027 GMT
  host: openqr.io
  hsts: true
  hsts_max_age: 2592000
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
name: OpenQR.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenQR.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: OpenQR.io
provider_slug: openqr-io
slug: openqr-io-domain-security
source_filename: openqr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openqr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:17:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: openqr.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openqr-io/security/openqr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Marketing
- Analytics
- MCP
- Link Management
---
