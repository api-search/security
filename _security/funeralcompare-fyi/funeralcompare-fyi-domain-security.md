---
api_specs:
- filename: funeralcompare-fyi-academy-api-openapi.yml
  format: yaml
  label: FuneralCompare Academy API
  slug: funeralcompare-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-academy-api-openapi.yml
- filename: funeralcompare-fyi-admin-api-openapi.yml
  format: yaml
  label: FuneralCompare Admin API
  slug: funeralcompare-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-admin-api-openapi.yml
- filename: funeralcompare-fyi-categories-api-openapi.yml
  format: yaml
  label: FuneralCompare Categories API
  slug: funeralcompare-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-categories-api-openapi.yml
- filename: funeralcompare-fyi-certificates-api-openapi.yml
  format: yaml
  label: FuneralCompare Certificates API
  slug: funeralcompare-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-certificates-api-openapi.yml
- filename: funeralcompare-fyi-listings-api-openapi.yml
  format: yaml
  label: FuneralCompare Listings API
  slug: funeralcompare-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-listings-api-openapi.yml
- filename: funeralcompare-fyi-places-api-openapi.yml
  format: yaml
  label: FuneralCompare Places API
  slug: funeralcompare-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-places-api-openapi.yml
- filename: funeralcompare-fyi-product-categories-api-openapi.yml
  format: yaml
  label: FuneralCompare Product Categories API
  slug: funeralcompare-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-product-categories-api-openapi.yml
- filename: funeralcompare-fyi-products-api-openapi.yml
  format: yaml
  label: FuneralCompare Products API
  slug: funeralcompare-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-products-api-openapi.yml
- filename: funeralcompare-fyi-sources-api-openapi.yml
  format: yaml
  label: FuneralCompare Sources API
  slug: funeralcompare-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-sources-api-openapi.yml
- filename: funeralcompare-fyi-sponsor-api-openapi.yml
  format: yaml
  label: FuneralCompare Sponsor API
  slug: funeralcompare-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-sponsor-api-openapi.yml
- filename: funeralcompare-fyi-stats-api-openapi.yml
  format: yaml
  label: FuneralCompare Stats API
  slug: funeralcompare-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funeralcompare-fyi/openapi/funeralcompare-fyi-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: funeralcompare.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 12:53:40 2027 GMT
  host: funeralcompare.fyi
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
name: FuneralCompare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FuneralCompare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FuneralCompare
provider_slug: funeralcompare-fyi
slug: funeralcompare-fyi-domain-security
source_filename: funeralcompare-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: funeralcompare.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:53:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: funeralcompare.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/funeralcompare-fyi/security/funeralcompare-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Funeral
- Directory
- Planning
---
