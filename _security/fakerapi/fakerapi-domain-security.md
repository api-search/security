---
api_specs:
- filename: fakerapi-addresses-api-openapi.yml
  format: yaml
  label: FakerAPI Addresses API
  slug: fakerapi-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-addresses-api-openapi.yml
- filename: fakerapi-books-api-openapi.yml
  format: yaml
  label: FakerAPI Books API
  slug: fakerapi-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-books-api-openapi.yml
- filename: fakerapi-companies-api-openapi.yml
  format: yaml
  label: FakerAPI Companies API
  slug: fakerapi-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-companies-api-openapi.yml
- filename: fakerapi-custom-api-openapi.yml
  format: yaml
  label: FakerAPI Custom API
  slug: fakerapi-custom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-custom-api-openapi.yml
- filename: fakerapi-images-api-openapi.yml
  format: yaml
  label: FakerAPI Images API
  slug: fakerapi-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-images-api-openapi.yml
- filename: fakerapi-persons-api-openapi.yml
  format: yaml
  label: FakerAPI Persons API
  slug: fakerapi-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-persons-api-openapi.yml
- filename: fakerapi-places-api-openapi.yml
  format: yaml
  label: FakerAPI Places API
  slug: fakerapi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-places-api-openapi.yml
- filename: fakerapi-products-api-openapi.yml
  format: yaml
  label: FakerAPI Products API
  slug: fakerapi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-products-api-openapi.yml
- filename: fakerapi-texts-api-openapi.yml
  format: yaml
  label: FakerAPI Texts API
  slug: fakerapi-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-texts-api-openapi.yml
- filename: fakerapi-users-api-openapi.yml
  format: yaml
  label: FakerAPI Users API
  slug: fakerapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fakerapi/openapi/fakerapi-users-api-openapi.yml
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
  domain: fakerapi.it
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 08:05:29 2027 GMT
  host: fakerapi.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FakerAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FakerAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FakerAPI
provider_slug: fakerapi
slug: fakerapi-domain-security
source_filename: fakerapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fakerapi.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 08:05:29 2027 GMT\n  hsts: false\ndomains:\n- domain: fakerapi.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fakerapi/security/fakerapi-domain-security.yml
summary_line: TLSv1.2
tags:
- Test Data
- Fake Data
- Mocking
- Developer Tools
- Open Source
- Public APIs
---
