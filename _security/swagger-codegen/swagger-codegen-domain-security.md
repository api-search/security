---
api_specs:
- filename: swagger-codegen-clients-api-openapi.yml
  format: yaml
  label: Swagger Codegen Clients API
  slug: swagger-codegen-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swagger-codegen/openapi/swagger-codegen-clients-api-openapi.yml
- filename: swagger-codegen-documentation-api-openapi.yml
  format: yaml
  label: Swagger Codegen Documentation API
  slug: swagger-codegen-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swagger-codegen/openapi/swagger-codegen-documentation-api-openapi.yml
- filename: swagger-codegen-servers-api-openapi.yml
  format: yaml
  label: Swagger Codegen Servers API
  slug: swagger-codegen-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swagger-codegen/openapi/swagger-codegen-servers-api-openapi.yml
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
  domain: swagger.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 31 03:00:16 2027 GMT
  host: swagger.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: generator3.swagger.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: generator.swagger.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swagger Codegen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swagger Codegen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swagger Codegen
provider_slug: swagger-codegen
slug: swagger-codegen-domain-security
source_filename: swagger-codegen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swagger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:00:16 2027 GMT\n  hsts: false\n- host: generator3.swagger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\n- host: generator.swagger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: swagger.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swagger-codegen/security/swagger-codegen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Client Library
- Code Generation
- Open Source
- OpenAPI
- SDK
- SDK Generation
---
