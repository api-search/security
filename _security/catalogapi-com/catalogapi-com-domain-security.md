---
api_specs:
- filename: catalogapi-com-cart-api-openapi.yml
  format: yaml
  label: catalogapi-com Cart API
  slug: catalogapi-com-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalogapi-com/openapi/catalogapi-com-cart-api-openapi.yml
- filename: catalogapi-com-catalog-api-openapi.yml
  format: yaml
  label: catalogapi-com Catalog API
  slug: catalogapi-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalogapi-com/openapi/catalogapi-com-catalog-api-openapi.yml
- filename: catalogapi-com-health-api-openapi.yml
  format: yaml
  label: catalogapi-com Health API
  slug: catalogapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalogapi-com/openapi/catalogapi-com-health-api-openapi.yml
- filename: catalogapi-com-order-api-openapi.yml
  format: yaml
  label: catalogapi-com Order API
  slug: catalogapi-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catalogapi-com/openapi/catalogapi-com-order-api-openapi.yml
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
  domain: catalogapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: catalogapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: api.catalogapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: catalogapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for catalogapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: catalogapi-com
provider_slug: catalogapi-com
slug: catalogapi-com-domain-security
source_filename: catalogapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: catalogapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.catalogapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: catalogapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catalogapi-com/security/catalogapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Rewards
- Gift Cards
- Global
---
