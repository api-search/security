---
api_specs:
- filename: openapi-generator-clients-api-openapi.yml
  format: yaml
  label: OpenAPI Generator Clients API
  slug: openapi-generator-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openapi-generator/openapi/openapi-generator-clients-api-openapi.yml
- filename: openapi-generator-servers-api-openapi.yml
  format: yaml
  label: OpenAPI Generator Servers API
  slug: openapi-generator-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openapi-generator/openapi/openapi-generator-servers-api-openapi.yml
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
  domain: openapi-generator.tech
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 03:21:20 2027 GMT
  host: openapi-generator.tech
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 22:06:00 2027 GMT
  host: api.openapi-generator.tech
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenAPI Generator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenAPI Generator, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenAPI Generator
provider_slug: openapi-generator
slug: openapi-generator-domain-security
source_filename: openapi-generator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openapi-generator.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 03:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.openapi-generator.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:06:00 2027 GMT\n  hsts: false\ndomains:\n- domain: openapi-generator.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openapi-generator/security/openapi-generator-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Code Generation
- Documentation
- Open Source
- OpenAPI
- SDK
- API Tooling
- Developer Tools
- Swagger
- Server Stubs
- Codegen
- SDK Generation
---
