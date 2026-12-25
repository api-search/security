---
api_specs:
- filename: placefeed-io-account-api-openapi.yml
  format: yaml
  label: Placefeed Account API
  slug: placefeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-account-api-openapi.yml
- filename: placefeed-io-billing-api-openapi.yml
  format: yaml
  label: Placefeed Billing API
  slug: placefeed-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-billing-api-openapi.yml
- filename: placefeed-io-jobs-api-openapi.yml
  format: yaml
  label: Placefeed Jobs API
  slug: placefeed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-jobs-api-openapi.yml
- filename: placefeed-io-places-api-openapi.yml
  format: yaml
  label: Placefeed Places API
  slug: placefeed-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placefeed-io/openapi/placefeed-io-places-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: placefeed.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 18 22:29:08 2027 GMT
  host: placefeed.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Placefeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Placefeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Placefeed
provider_slug: placefeed-io
slug: placefeed-io-domain-security
source_filename: placefeed-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: placefeed.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 22:29:08 2027 GMT\n  hsts: null\ndomains:\n- domain: placefeed.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/placefeed-io/security/placefeed-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Local Business Data
- Places
- Lead Generation
- Business Listings
- MCP
- Geolocation
---
