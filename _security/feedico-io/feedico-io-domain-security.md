---
api_specs:
- filename: feedico-io-auth-api-openapi.yml
  format: yaml
  label: feedico-io Auth API
  slug: feedico-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-auth-api-openapi.yml
- filename: feedico-io-catalog-api-openapi.yml
  format: yaml
  label: feedico-io Catalog API
  slug: feedico-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-catalog-api-openapi.yml
- filename: feedico-io-coupons-api-openapi.yml
  format: yaml
  label: feedico-io Coupons API
  slug: feedico-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-coupons-api-openapi.yml
- filename: feedico-io-firms-api-openapi.yml
  format: yaml
  label: feedico-io Firms API
  slug: feedico-io-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-firms-api-openapi.yml
- filename: feedico-io-global-catalogue-api-openapi.yml
  format: yaml
  label: feedico-io Global catalogue API
  slug: feedico-io-global-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-global-catalogue-api-openapi.yml
- filename: feedico-io-health-api-openapi.yml
  format: yaml
  label: feedico-io Health API
  slug: feedico-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-health-api-openapi.yml
- filename: feedico-io-products-api-openapi.yml
  format: yaml
  label: feedico-io Products API
  slug: feedico-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-products-api-openapi.yml
- filename: feedico-io-user-api-openapi.yml
  format: yaml
  label: feedico-io User API
  slug: feedico-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedico-io/openapi/feedico-io-user-api-openapi.yml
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
  domain: feedico.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 07:02:38 2027 GMT
  host: feedico.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 07:02:38 2027 GMT
  host: api.feedico.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 10:23:30 2027 GMT
  host: partner.feedico.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: feedico-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for feedico-io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: feedico-io
provider_slug: feedico-io
slug: feedico-io-domain-security
source_filename: feedico-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedico.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.feedico.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner.feedico.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:23:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feedico.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedico-io/security/feedico-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliates
- Marketing
- E-Commerce
- Coupons
---
