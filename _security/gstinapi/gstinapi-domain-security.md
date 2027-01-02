---
api_specs:
- filename: gstinapi-bulk-api-openapi.yml
  format: yaml
  label: GSTIN API Bulk API
  slug: gstinapi-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstinapi/openapi/gstinapi-bulk-api-openapi.yml
- filename: gstinapi-verification-api-openapi.yml
  format: yaml
  label: GSTIN API Verification API
  slug: gstinapi-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gstinapi/openapi/gstinapi-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gstinapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 11:39:59 2027 GMT
  host: gstinapi.com
  hsts: false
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
name: GSTIN API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GSTIN API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: GSTIN API
provider_slug: gstinapi
slug: gstinapi-domain-security
source_filename: gstinapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gstinapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:39:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gstinapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gstinapi/security/gstinapi-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- GST
- India
- Taxation
---
