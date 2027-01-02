---
api_specs:
- filename: listings-api-analytics-api-openapi.yml
  format: yaml
  label: Listings API Analytics API
  slug: listings-api-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-analytics-api-openapi.yml
- filename: listings-api-connected-accounts-api-openapi.yml
  format: yaml
  label: Listings API Connected Accounts API
  slug: listings-api-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-connected-accounts-api-openapi.yml
- filename: listings-api-listings-api-openapi.yml
  format: yaml
  label: Listings API Listings API
  slug: listings-api-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-listings-api-openapi.yml
- filename: listings-api-locations-api-openapi.yml
  format: yaml
  label: Listings API Locations API
  slug: listings-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-locations-api-openapi.yml
- filename: listings-api-posts-api-openapi.yml
  format: yaml
  label: Listings API Posts API
  slug: listings-api-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-posts-api-openapi.yml
- filename: listings-api-reviews-api-openapi.yml
  format: yaml
  label: Listings API Reviews API
  slug: listings-api-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-reviews-api-openapi.yml
- filename: listings-api-supporting-apis-api-openapi.yml
  format: yaml
  label: Listings API Supporting APIs API
  slug: listings-api-supporting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-supporting-apis-api-openapi.yml
- filename: listings-api-day-pass-api-openapi.yml
  format: yaml
  label: Listings API Day pass API
  slug: listings-api-day-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-day-pass-api-openapi.yml
- filename: listings-api-social-api-openapi.yml
  format: yaml
  label: Listings API Social API
  slug: listings-api-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listings-api/openapi/listings-api-social-api-openapi.yml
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
  domain: listingsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 22 00:45:49 2027 GMT
  host: listingsapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 00:42:40 2027 GMT
  host: docs.listingsapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Listings API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Listings API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Listings API
provider_slug: listings-api
slug: listings-api-domain-security
source_filename: listings-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: listingsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 00:45:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.listingsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 00:42:40 2027 GMT\n  hsts: false\ndomains:\n- domain: listingsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listings-api/security/listings-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Listings
- Local SEO
- Location
- Reviews
- Google Business Profile
- Analytics
- Citation Management
- Local Marketing
- Social publishing
- MCP
- Agent-Native
---
