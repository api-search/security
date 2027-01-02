---
api_specs:
- filename: halo-connect-sites-api-openapi.yml
  format: yaml
  label: Halo Connect Sites API
  slug: halo-connect-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-sites-api-openapi.yml
- filename: halo-connect-tokens-api-openapi.yml
  format: yaml
  label: Halo Connect Tokens API
  slug: halo-connect-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-tokens-api-openapi.yml
- filename: halo-connect-fhir-api-openapi.yml
  format: yaml
  label: Halo Connect FHIR API
  slug: halo-connect-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-fhir-api-openapi.yml
- filename: halo-connect-registered-queries-api-openapi.yml
  format: yaml
  label: Halo Connect Registered Queries API
  slug: halo-connect-registered-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-registered-queries-api-openapi.yml
- filename: halo-connect-sql-passthrough-api-openapi.yml
  format: yaml
  label: Halo Connect SQL Passthrough API
  slug: halo-connect-sql-passthrough-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halo-connect/openapi/halo-connect-sql-passthrough-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@haloconnect.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: haloconnect.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
hosts:
- cert_expires: Feb 26 22:35:48 2027 GMT
  host: haloconnect.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: docs.haloconnect.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:25:17 2027 GMT
  host: api.haloconnect.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Halo Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Halo Connect, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Halo Connect
provider_slug: halo-connect
slug: halo-connect-domain-security
source_filename: halo-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: haloconnect.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:35:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.haloconnect.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.haloconnect.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:25:17 2027 GMT\n  hsts: null\ndomains:\n- domain: haloconnect.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@haloconnect.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/halo-connect/security/halo-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Australia
- FHIR
- HL7
- Interoperability
- Electronic Health Records
- Practice Management
- Primary Care
- AU Base
- Health Data
---
