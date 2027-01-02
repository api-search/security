---
api_specs:
- filename: stratadb-io-companies-api-openapi.yml
  format: yaml
  label: StrataDB Companies API
  slug: stratadb-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-companies-api-openapi.yml
- filename: stratadb-io-events-api-openapi.yml
  format: yaml
  label: StrataDB Events API
  slug: stratadb-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-events-api-openapi.yml
- filename: stratadb-io-me-api-openapi.yml
  format: yaml
  label: StrataDB Me API
  slug: stratadb-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-me-api-openapi.yml
- filename: stratadb-io-search-api-openapi.yml
  format: yaml
  label: StrataDB Search API
  slug: stratadb-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-search-api-openapi.yml
- filename: stratadb-io-technologies-api-openapi.yml
  format: yaml
  label: StrataDB Technologies API
  slug: stratadb-io-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-technologies-api-openapi.yml
- filename: stratadb-io-watchlist-api-openapi.yml
  format: yaml
  label: StrataDB Watchlist API
  slug: stratadb-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-watchlist-api-openapi.yml
- filename: stratadb-io-webhooks-api-openapi.yml
  format: yaml
  label: StrataDB Webhooks API
  slug: stratadb-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stratadb.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 21:16:57 2027 GMT
  host: stratadb.io
  hsts: true
  hsts_max_age: 31536000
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
name: StrataDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StrataDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StrataDB
provider_slug: stratadb-io
slug: stratadb-io-domain-security
source_filename: stratadb-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stratadb.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:16:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stratadb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stratadb-io/security/stratadb-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Technology
- Data
- API
- Platform
---
