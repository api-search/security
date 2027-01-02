---
api_specs:
- filename: apixies-io-converter-api-openapi.yml
  format: yaml
  label: Apixies Converter API
  slug: apixies-io-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-converter-api-openapi.yml
- filename: apixies-io-generator-api-openapi.yml
  format: yaml
  label: Apixies Generator API
  slug: apixies-io-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-generator-api-openapi.yml
- filename: apixies-io-inspector-api-openapi.yml
  format: yaml
  label: Apixies Inspector API
  slug: apixies-io-inspector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-inspector-api-openapi.yml
- filename: apixies-io-lookup-api-openapi.yml
  format: yaml
  label: Apixies Lookup API
  slug: apixies-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-lookup-api-openapi.yml
- filename: apixies-io-system-api-openapi.yml
  format: yaml
  label: Apixies System API
  slug: apixies-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apixies.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 13:10:17 2027 GMT
  host: apixies.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apixies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apixies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Apixies
provider_slug: apixies-io
slug: apixies-io-domain-security
source_filename: apixies-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apixies.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 21 13:10:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: apixies.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apixies-io/security/apixies-io-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Developer Tools
- Utilities
- SSL
- DNS
- Email Verification
- PDF Generation
- Data Conversion
- MCP
- Web Inspection
---
