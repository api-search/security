---
api_specs:
- filename: apitemplate-create-api-openapi.yml
  format: yaml
  label: APITemplate.io Create API
  slug: apitemplate-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-api-openapi.yml
- filename: apitemplate-create-image-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Image API
  slug: apitemplate-create-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-image-api-openapi.yml
- filename: apitemplate-create-pdf-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf API
  slug: apitemplate-create-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-api-openapi.yml
- filename: apitemplate-create-pdf-from-html-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Html API
  slug: apitemplate-create-pdf-from-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-html-api-openapi.yml
- filename: apitemplate-create-pdf-from-url-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Url API
  slug: apitemplate-create-pdf-from-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-url-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id API
  slug: apitemplate-create-template-id-template-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Export Type Export Type Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Webhook 1 Webhook Url Call Back Url Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-delete-object-api-openapi.yml
  format: yaml
  label: APITemplate.io Delete Object API
  slug: apitemplate-delete-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-delete-object-api-openapi.yml
- filename: apitemplate-list-objects-api-openapi.yml
  format: yaml
  label: APITemplate.io List Objects API
  slug: apitemplate-list-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-objects-api-openapi.yml
- filename: apitemplate-list-templates-api-openapi.yml
  format: yaml
  label: APITemplate.io List Templates API
  slug: apitemplate-list-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-templates-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: apitemplate.io
  spf: true
hosts:
- cert_expires: Jan 11 05:28:11 2027 GMT
  host: apitemplate.io
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 07:21:30 2027 GMT
  host: rest.apitemplate.io
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 07:21:30 2027 GMT
  host: rest-au.apitemplate.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: APITemplate.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APITemplate.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: APITemplate.io
provider_slug: apitemplate
slug: apitemplate-domain-security
source_filename: apitemplate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apitemplate.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 05:28:11 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: rest.apitemplate.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:21:30 2027 GMT\n  hsts: null\n- host: rest-au.apitemplate.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:21:30 2027 GMT\n  hsts: null\ndomains:\n- domain: apitemplate.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apitemplate/security/apitemplate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Generation
- PDF
- Image
- Templates
- Jinja2
---
