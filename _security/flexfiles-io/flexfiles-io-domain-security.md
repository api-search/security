---
api_specs:
- filename: flexfiles-io-auth-check-api-openapi.yml
  format: yaml
  label: FlexFiles Auth Check API
  slug: flexfiles-io-auth-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-auth-check-api-openapi.yml
- filename: flexfiles-io-contacts-api-openapi.yml
  format: yaml
  label: FlexFiles Contacts API
  slug: flexfiles-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-contacts-api-openapi.yml
- filename: flexfiles-io-conversions-api-openapi.yml
  format: yaml
  label: FlexFiles Conversions API
  slug: flexfiles-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-conversions-api-openapi.yml
- filename: flexfiles-io-document-requests-api-openapi.yml
  format: yaml
  label: FlexFiles Document requests API
  slug: flexfiles-io-document-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-document-requests-api-openapi.yml
- filename: flexfiles-io-tools-api-openapi.yml
  format: yaml
  label: FlexFiles Tools API
  slug: flexfiles-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flexfiles.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 00:27:35 2027 GMT
  host: flexfiles.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FlexFiles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlexFiles, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FlexFiles
provider_slug: flexfiles-io
slug: flexfiles-io-domain-security
source_filename: flexfiles-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flexfiles.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:27:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flexfiles.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexfiles-io/security/flexfiles-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Conversion
- AI Document Assistant
- E-Signature
---
