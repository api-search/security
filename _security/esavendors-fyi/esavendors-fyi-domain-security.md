---
api_specs:
- filename: esavendors-fyi-academy-api-openapi.yml
  format: yaml
  label: ESA Vendors Academy API
  slug: esavendors-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-academy-api-openapi.yml
- filename: esavendors-fyi-admin-api-openapi.yml
  format: yaml
  label: ESA Vendors Admin API
  slug: esavendors-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-admin-api-openapi.yml
- filename: esavendors-fyi-categories-api-openapi.yml
  format: yaml
  label: ESA Vendors Categories API
  slug: esavendors-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-categories-api-openapi.yml
- filename: esavendors-fyi-certificates-api-openapi.yml
  format: yaml
  label: ESA Vendors Certificates API
  slug: esavendors-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-certificates-api-openapi.yml
- filename: esavendors-fyi-listings-api-openapi.yml
  format: yaml
  label: ESA Vendors Listings API
  slug: esavendors-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-listings-api-openapi.yml
- filename: esavendors-fyi-places-api-openapi.yml
  format: yaml
  label: ESA Vendors Places API
  slug: esavendors-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-places-api-openapi.yml
- filename: esavendors-fyi-product-categories-api-openapi.yml
  format: yaml
  label: ESA Vendors Product Categories API
  slug: esavendors-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-product-categories-api-openapi.yml
- filename: esavendors-fyi-products-api-openapi.yml
  format: yaml
  label: ESA Vendors Products API
  slug: esavendors-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-products-api-openapi.yml
- filename: esavendors-fyi-sources-api-openapi.yml
  format: yaml
  label: ESA Vendors Sources API
  slug: esavendors-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-sources-api-openapi.yml
- filename: esavendors-fyi-sponsor-api-openapi.yml
  format: yaml
  label: ESA Vendors Sponsor API
  slug: esavendors-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-sponsor-api-openapi.yml
- filename: esavendors-fyi-stats-api-openapi.yml
  format: yaml
  label: ESA Vendors Stats API
  slug: esavendors-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esavendors-fyi/openapi/esavendors-fyi-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: esavendors.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 13:24:02 2027 GMT
  host: esavendors.fyi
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
name: ESA Vendors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ESA Vendors, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ESA Vendors
provider_slug: esavendors-fyi
slug: esavendors-fyi-domain-security
source_filename: esavendors-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: esavendors.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:24:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: esavendors.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esavendors-fyi/security/esavendors-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education vendors
- Directory
- Education savings accounts
- Tutors
- Curriculum sellers
- Online schools
- Microschools
- Private Schools
---
