---
api_specs:
- filename: andrewsfreebies-com-categories-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Categories API
  slug: andrewsfreebies-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-categories-api-openapi.yml
- filename: andrewsfreebies-com-coverage-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Coverage API
  slug: andrewsfreebies-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-coverage-api-openapi.yml
- filename: andrewsfreebies-com-entitlements-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Entitlements API
  slug: andrewsfreebies-com-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-entitlements-api-openapi.yml
- filename: andrewsfreebies-com-flags-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Flags API
  slug: andrewsfreebies-com-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-flags-api-openapi.yml
- filename: andrewsfreebies-com-freshness-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Freshness API
  slug: andrewsfreebies-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-freshness-api-openapi.yml
- filename: andrewsfreebies-com-outcomes-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Outcomes API
  slug: andrewsfreebies-com-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-outcomes-api-openapi.yml
- filename: andrewsfreebies-com-search-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Search API
  slug: andrewsfreebies-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-search-api-openapi.yml
- filename: andrewsfreebies-com-sources-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Sources API
  slug: andrewsfreebies-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-sources-api-openapi.yml
- filename: andrewsfreebies-com-stats-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Stats API
  slug: andrewsfreebies-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-stats-api-openapi.yml
- filename: andrewsfreebies-com-taxonomy-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Taxonomy API
  slug: andrewsfreebies-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-taxonomy-api-openapi.yml
- filename: andrewsfreebies-com-trials-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Trials API
  slug: andrewsfreebies-com-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-trials-api-openapi.yml
- filename: andrewsfreebies-com-verification-api-openapi.yml
  format: yaml
  label: Andrew’s Freebies Verification API
  slug: andrewsfreebies-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andrewsfreebies-com/openapi/andrewsfreebies-com-verification-api-openapi.yml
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
  domain: andrewsfreebies.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 18:24:48 2027 GMT
  host: andrewsfreebies.com
  hsts: false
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
name: Andrew’s Freebies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andrew’s Freebies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Andrew’s Freebies
provider_slug: andrewsfreebies-com
slug: andrewsfreebies-com-domain-security
source_filename: andrewsfreebies-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: andrewsfreebies.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:24:48 2027 GMT\n  hsts: false\ndomains:\n- domain: andrewsfreebies.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andrewsfreebies-com/security/andrewsfreebies-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Freebies
- Savings
- Cashback
- Bonuses
- Trials
- Deals
---
