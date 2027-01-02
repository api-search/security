---
api_specs:
- filename: arity-activation-api-openapi.yml
  format: yaml
  label: Arity Activation API
  slug: arity-activation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-activation-api-openapi.yml
- filename: arity-authentication-api-openapi.yml
  format: yaml
  label: Arity Authentication API
  slug: arity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-authentication-api-openapi.yml
- filename: arity-booking-api-documentation-api-openapi.yml
  format: yaml
  label: Arity Booking API Documentation API
  slug: arity-booking-api-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-booking-api-documentation-api-openapi.yml
- filename: arity-prequalcredit-api-openapi.yml
  format: yaml
  label: Arity Pre Qual Credit API
  slug: arity-prequalcredit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-prequalcredit-api-openapi.yml
- filename: arity-registration-api-openapi.yml
  format: yaml
  label: Arity Registration API
  slug: arity-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-registration-api-openapi.yml
- filename: arity-scoring-api-openapi.yml
  format: yaml
  label: Arity Scoring API
  slug: arity-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-scoring-api-openapi.yml
- filename: arity-trip-intelligence-api-openapi.yml
  format: yaml
  label: Arity Trip Intelligence API
  slug: arity-trip-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arity/openapi/arity-trip-intelligence-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arity.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 28 14:51:49 2027 GMT
  host: arity.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 07:50:54 2027 GMT
  host: apidocs.arity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: api.arity.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arity, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arity
provider_slug: arity
slug: arity-domain-security
source_filename: arity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:51:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: apidocs.arity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:50:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.arity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: arity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arity/security/arity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telematics
- Mobility Data
- Insurance
- Driving Behavior
- Analytics
- Location Data
---
