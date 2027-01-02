---
api_specs:
- filename: valjeanspecialty-account-api-openapi.yml
  format: yaml
  label: Valjean Specialty Account API
  slug: valjeanspecialty-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-account-api-openapi.yml
- filename: valjeanspecialty-answers-api-openapi.yml
  format: yaml
  label: Valjean Specialty Answers API
  slug: valjeanspecialty-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-answers-api-openapi.yml
- filename: valjeanspecialty-appetite-api-openapi.yml
  format: yaml
  label: Valjean Specialty Appetite API
  slug: valjeanspecialty-appetite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-appetite-api-openapi.yml
- filename: valjeanspecialty-bind-api-openapi.yml
  format: yaml
  label: Valjean Specialty Bind API
  slug: valjeanspecialty-bind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-bind-api-openapi.yml
- filename: valjeanspecialty-documents-api-openapi.yml
  format: yaml
  label: Valjean Specialty Documents API
  slug: valjeanspecialty-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-documents-api-openapi.yml
- filename: valjeanspecialty-events-api-openapi.yml
  format: yaml
  label: Valjean Specialty Events API
  slug: valjeanspecialty-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-events-api-openapi.yml
- filename: valjeanspecialty-instant-quotes-api-openapi.yml
  format: yaml
  label: Valjean Specialty Instant quotes API
  slug: valjeanspecialty-instant-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-instant-quotes-api-openapi.yml
- filename: valjeanspecialty-invoices-api-openapi.yml
  format: yaml
  label: Valjean Specialty Invoices API
  slug: valjeanspecialty-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-invoices-api-openapi.yml
- filename: valjeanspecialty-policies-api-openapi.yml
  format: yaml
  label: Valjean Specialty Policies API
  slug: valjeanspecialty-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-policies-api-openapi.yml
- filename: valjeanspecialty-public-api-openapi.yml
  format: yaml
  label: Valjean Specialty Public API
  slug: valjeanspecialty-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-public-api-openapi.yml
- filename: valjeanspecialty-quotes-api-openapi.yml
  format: yaml
  label: Valjean Specialty Quotes API
  slug: valjeanspecialty-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-quotes-api-openapi.yml
- filename: valjeanspecialty-requirements-api-openapi.yml
  format: yaml
  label: Valjean Specialty Requirements API
  slug: valjeanspecialty-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-requirements-api-openapi.yml
- filename: valjeanspecialty-submissions-api-openapi.yml
  format: yaml
  label: Valjean Specialty Submissions API
  slug: valjeanspecialty-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-submissions-api-openapi.yml
- filename: valjeanspecialty-webhooks-api-openapi.yml
  format: yaml
  label: Valjean Specialty Webhooks API
  slug: valjeanspecialty-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valjeanspecialty/openapi/valjeanspecialty-webhooks-api-openapi.yml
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
  domain: valjeanspecialty.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 16:03:42 2027 GMT
  host: valjeanspecialty.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 14:18:48 2027 GMT
  host: docs.valjeanspecialty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 16:46:23 2027 GMT
  host: api.valjeanspecialty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Valjean Specialty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valjean Specialty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Valjean Specialty
provider_slug: valjeanspecialty
slug: valjeanspecialty-domain-security
source_filename: valjeanspecialty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valjeanspecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:03:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.valjeanspecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 14:18:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.valjeanspecialty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:46:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: valjeanspecialty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valjeanspecialty/security/valjeanspecialty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Wholesale
- Brokerage
- E&S
- Insurance Tech
---
