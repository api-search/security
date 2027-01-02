---
api_specs:
- filename: documenso-documents-api-openapi.yml
  format: yaml
  label: Documenso Documents API
  slug: documenso-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documenso/openapi/documenso-documents-api-openapi.yml
- filename: documenso-fields-api-openapi.yml
  format: yaml
  label: Documenso Fields API
  slug: documenso-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documenso/openapi/documenso-fields-api-openapi.yml
- filename: documenso-recipients-api-openapi.yml
  format: yaml
  label: Documenso Recipients API
  slug: documenso-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documenso/openapi/documenso-recipients-api-openapi.yml
- filename: documenso-templates-api-openapi.yml
  format: yaml
  label: Documenso Templates API
  slug: documenso-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/documenso/openapi/documenso-templates-api-openapi.yml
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
  domain: documenso.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 11:45:27 2027 GMT
  host: documenso.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 05:36:00 2027 GMT
  host: docs.documenso.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: app.documenso.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Documenso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Documenso, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Documenso
provider_slug: documenso
slug: documenso-domain-security
source_filename: documenso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: documenso.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:45:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.documenso.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 05:36:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.documenso.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: documenso.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/documenso/security/documenso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Documents
- Signing
- Open Source
- DocuSign Alternative
---
