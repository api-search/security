---
api_specs:
- filename: digio-documents-api-openapi.yml
  format: yaml
  label: Digio Documents API
  slug: digio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-documents-api-openapi.yml
- filename: digio-emandate-api-openapi.yml
  format: yaml
  label: Digio eMandate API
  slug: digio-emandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-emandate-api-openapi.yml
- filename: digio-kyc-api-openapi.yml
  format: yaml
  label: Digio KYC API
  slug: digio-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-kyc-api-openapi.yml
- filename: digio-client-api-openapi.yml
  format: yaml
  label: Digio Client API
  slug: digio-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-client-api-openapi.yml
- filename: digio-form-api-openapi.yml
  format: yaml
  label: Digio Form API
  slug: digio-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-form-api-openapi.yml
- filename: digio-sign-api-openapi.yml
  format: yaml
  label: Digio Sign API
  slug: digio-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-sign-api-openapi.yml
- filename: digio-user-api-openapi.yml
  format: yaml
  label: Digio User API
  slug: digio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-user-api-openapi.yml
- filename: digio-e-sign-api-openapi.yml
  format: yaml
  label: Digiotech Solutions Private Limited e Sign API
  slug: digio-e-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digio/openapi/digio-e-sign-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: digio.in
  spf: true
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.digio.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: documentation.digio.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.digio.in
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Digiotech Solutions Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digiotech Solutions Private Limited, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Digiotech Solutions Private Limited
provider_slug: digio
slug: digio-domain-security
source_filename: digio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.digio.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.digio.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.digio.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: digio.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digio/security/digio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- KYC
- eNACH
- E Mandate
- Digital Signature
- India
- Fintech
- Identity Verification
---
