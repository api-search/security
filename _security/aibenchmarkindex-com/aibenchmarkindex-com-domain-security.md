---
api_specs:
- filename: aibenchmarkindex-com-admin-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Admin API
  slug: aibenchmarkindex-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-admin-api-openapi.yml
- filename: aibenchmarkindex-com-categories-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Categories API
  slug: aibenchmarkindex-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-categories-api-openapi.yml
- filename: aibenchmarkindex-com-listings-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Listings API
  slug: aibenchmarkindex-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-listings-api-openapi.yml
- filename: aibenchmarkindex-com-places-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Places API
  slug: aibenchmarkindex-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-places-api-openapi.yml
- filename: aibenchmarkindex-com-product-categories-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Product Categories API
  slug: aibenchmarkindex-com-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-product-categories-api-openapi.yml
- filename: aibenchmarkindex-com-products-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Products API
  slug: aibenchmarkindex-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-products-api-openapi.yml
- filename: aibenchmarkindex-com-sources-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Sources API
  slug: aibenchmarkindex-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-sources-api-openapi.yml
- filename: aibenchmarkindex-com-stats-api-openapi.yml
  format: yaml
  label: AI Benchmark Index Stats API
  slug: aibenchmarkindex-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibenchmarkindex-com/openapi/aibenchmarkindex-com-stats-api-openapi.yml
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
  domain: aibenchmarkindex.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 16:34:46 2027 GMT
  host: aibenchmarkindex.com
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
name: AI Benchmark Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Benchmark Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AI Benchmark Index
provider_slug: aibenchmarkindex-com
slug: aibenchmarkindex-com-domain-security
source_filename: aibenchmarkindex-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aibenchmarkindex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:34:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aibenchmarkindex.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aibenchmarkindex-com/security/aibenchmarkindex-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Benchmarks
- Data
- Open
- Searchable
- Index
---
