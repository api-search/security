---
api_specs:
- filename: vatstack-batches-api-openapi.yml
  format: yaml
  label: Vatstack Batches API
  slug: vatstack-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-batches-api-openapi.yml
- filename: vatstack-evidences-api-openapi.yml
  format: yaml
  label: Vatstack Evidences API
  slug: vatstack-evidences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-evidences-api-openapi.yml
- filename: vatstack-hits-api-openapi.yml
  format: yaml
  label: Vatstack Hits API
  slug: vatstack-hits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-hits-api-openapi.yml
- filename: vatstack-quotes-api-openapi.yml
  format: yaml
  label: Vatstack Quotes API
  slug: vatstack-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-quotes-api-openapi.yml
- filename: vatstack-rates-api-openapi.yml
  format: yaml
  label: Vatstack Rates API
  slug: vatstack-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-rates-api-openapi.yml
- filename: vatstack-supplies-api-openapi.yml
  format: yaml
  label: Vatstack Supplies API
  slug: vatstack-supplies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-supplies-api-openapi.yml
- filename: vatstack-validations-api-openapi.yml
  format: yaml
  label: Vatstack Validations API
  slug: vatstack-validations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vatstack/openapi/vatstack-validations-api-openapi.yml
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
  domain: vatstack.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - stripe
hosts:
- cert_expires: Mar 15 02:57:35 2027 GMT
  host: vatstack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 03:35:36 2027 GMT
  host: api.vatstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vatstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vatstack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vatstack
provider_slug: vatstack
slug: vatstack-domain-security
source_filename: vatstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vatstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 02:57:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vatstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 03:35:36 2027 GMT\n  hsts: null\ndomains:\n- domain: vatstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vatstack/security/vatstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- VAT
- Tax
- Validation
- EU
- Europe
- Compliance
- Finance
- Business
---
