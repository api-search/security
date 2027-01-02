---
api_specs:
- filename: emitwise-facilities-api-openapi.yml
  format: yaml
  label: Emitwise Facilities API
  slug: emitwise-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitwise/openapi/emitwise-facilities-api-openapi.yml
- filename: emitwise-files-api-openapi.yml
  format: yaml
  label: Emitwise Files API
  slug: emitwise-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitwise/openapi/emitwise-files-api-openapi.yml
- filename: emitwise-projects-api-openapi.yml
  format: yaml
  label: Emitwise Projects API
  slug: emitwise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitwise/openapi/emitwise-projects-api-openapi.yml
- filename: emitwise-schema-api-openapi.yml
  format: yaml
  label: Emitwise Schema API
  slug: emitwise-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitwise/openapi/emitwise-schema-api-openapi.yml
- filename: emitwise-suppliers-api-openapi.yml
  format: yaml
  label: Emitwise Suppliers API
  slug: emitwise-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emitwise/openapi/emitwise-suppliers-api-openapi.yml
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
  domain: emitwise.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 28 03:16:21 2027 GMT
  host: emitwise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 14:43:28 2027 GMT
  host: docs.emitwise.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 31 00:35:47 2027 GMT
  host: api.emitwise.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Emitwise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emitwise, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Emitwise
provider_slug: emitwise
slug: emitwise-domain-security
source_filename: emitwise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emitwise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.emitwise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 14:43:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.emitwise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 31 00:35:47 2027 GMT\n  hsts: null\ndomains:\n- domain: emitwise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emitwise/security/emitwise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Carbon Accounting
- Greenhouse Gas
- Scope 3
- Supply Chain Emissions
- Product Carbon Footprint
- Sustainability
- ESG
- CDP
- CSRD
- GHG Protocol
- Climate
- Procurement
- Artificial Intelligence
---
