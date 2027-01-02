---
api_specs:
- filename: country-calling-codes-calling-codes-api-openapi.yml
  format: yaml
  label: Country Calling Codes Calling codes API
  slug: country-calling-codes-calling-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-calling-codes/openapi/country-calling-codes-calling-codes-api-openapi.yml
- filename: country-calling-codes-phone-formatting-api-openapi.yml
  format: yaml
  label: Country Calling Codes Phone formatting API
  slug: country-calling-codes-phone-formatting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-calling-codes/openapi/country-calling-codes-phone-formatting-api-openapi.yml
- filename: country-calling-codes-phone-workflows-api-openapi.yml
  format: yaml
  label: Country Calling Codes Phone workflows API
  slug: country-calling-codes-phone-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-calling-codes/openapi/country-calling-codes-phone-workflows-api-openapi.yml
- filename: country-calling-codes-service-api-openapi.yml
  format: yaml
  label: Country Calling Codes Service API
  slug: country-calling-codes-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/country-calling-codes/openapi/country-calling-codes-service-api-openapi.yml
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
  domain: countrycalling.codes
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 10:39:13 2027 GMT
  host: www.countrycalling.codes
  hsts: true
  hsts_max_age: 63072000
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
name: Country Calling Codes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Country Calling Codes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Country Calling Codes
provider_slug: country-calling-codes
slug: country-calling-codes-domain-security
source_filename: country-calling-codes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.countrycalling.codes\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 10:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: countrycalling.codes\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/country-calling-codes/security/country-calling-codes-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Reference
- Telecommunications
- Phone
- OpenAPI
- MCP
---
