---
api_specs:
- filename: marriagelicense-fyi-academy-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Academy API
  slug: marriagelicense-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-academy-api-openapi.yml
- filename: marriagelicense-fyi-admin-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Admin API
  slug: marriagelicense-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-admin-api-openapi.yml
- filename: marriagelicense-fyi-categories-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Categories API
  slug: marriagelicense-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-categories-api-openapi.yml
- filename: marriagelicense-fyi-certificates-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Certificates API
  slug: marriagelicense-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-certificates-api-openapi.yml
- filename: marriagelicense-fyi-listings-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Listings API
  slug: marriagelicense-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-listings-api-openapi.yml
- filename: marriagelicense-fyi-places-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Places API
  slug: marriagelicense-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-places-api-openapi.yml
- filename: marriagelicense-fyi-product-categories-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Product Categories API
  slug: marriagelicense-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-product-categories-api-openapi.yml
- filename: marriagelicense-fyi-products-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Products API
  slug: marriagelicense-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-products-api-openapi.yml
- filename: marriagelicense-fyi-sources-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Sources API
  slug: marriagelicense-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-sources-api-openapi.yml
- filename: marriagelicense-fyi-sponsor-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Sponsor API
  slug: marriagelicense-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-sponsor-api-openapi.yml
- filename: marriagelicense-fyi-stats-api-openapi.yml
  format: yaml
  label: MarriageLicense.fyi Stats API
  slug: marriagelicense-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marriagelicense-fyi/openapi/marriagelicense-fyi-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: marriagelicense.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 20:36:06 2027 GMT
  host: marriagelicense.fyi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MarriageLicense.fyi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarriageLicense.fyi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MarriageLicense.fyi
provider_slug: marriagelicense-fyi
slug: marriagelicense-fyi-domain-security
source_filename: marriagelicense-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marriagelicense.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:36:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: marriagelicense.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marriagelicense-fyi/security/marriagelicense-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marriage
- Directory
- Government
- Data
---
