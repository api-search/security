---
api_specs:
- filename: opioidtreatment-fyi-academy-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Academy API
  slug: opioidtreatment-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-academy-api-openapi.yml
- filename: opioidtreatment-fyi-admin-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Admin API
  slug: opioidtreatment-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-admin-api-openapi.yml
- filename: opioidtreatment-fyi-categories-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Categories API
  slug: opioidtreatment-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-categories-api-openapi.yml
- filename: opioidtreatment-fyi-certificates-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Certificates API
  slug: opioidtreatment-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-certificates-api-openapi.yml
- filename: opioidtreatment-fyi-listings-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Listings API
  slug: opioidtreatment-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-listings-api-openapi.yml
- filename: opioidtreatment-fyi-places-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Places API
  slug: opioidtreatment-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-places-api-openapi.yml
- filename: opioidtreatment-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Product Categories API
  slug: opioidtreatment-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-product-categories-api-openapi.yml
- filename: opioidtreatment-fyi-products-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Products API
  slug: opioidtreatment-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-products-api-openapi.yml
- filename: opioidtreatment-fyi-sources-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Sources API
  slug: opioidtreatment-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-sources-api-openapi.yml
- filename: opioidtreatment-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Sponsor API
  slug: opioidtreatment-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-sponsor-api-openapi.yml
- filename: opioidtreatment-fyi-stats-api-openapi.yml
  format: yaml
  label: Opioid Treatment Directory Stats API
  slug: opioidtreatment-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opioidtreatment-fyi/openapi/opioidtreatment-fyi-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: opioidtreatment.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 12:55:50 2027 GMT
  host: opioidtreatment.fyi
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
name: Opioid Treatment Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opioid Treatment Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Opioid Treatment Directory
provider_slug: opioidtreatment-fyi
slug: opioidtreatment-fyi-domain-security
source_filename: opioidtreatment-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opioidtreatment.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:55:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: opioidtreatment.fyi\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opioidtreatment-fyi/security/opioidtreatment-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Directory
- Opioid Treatment
---
