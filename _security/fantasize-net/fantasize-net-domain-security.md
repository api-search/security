---
api_specs:
- filename: fantasize-net-check-price-api-openapi.yml
  format: yaml
  label: Fantasize Check Price API
  slug: fantasize-net-check-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-check-price-api-openapi.yml
- filename: fantasize-net-compare-cruise-lines-api-openapi.yml
  format: yaml
  label: Fantasize Compare Cruise Lines API
  slug: fantasize-net-compare-cruise-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-compare-cruise-lines-api-openapi.yml
- filename: fantasize-net-cruise-options-api-openapi.yml
  format: yaml
  label: Fantasize Cruise Options API
  slug: fantasize-net-cruise-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-cruise-options-api-openapi.yml
- filename: fantasize-net-fare-index-api-openapi.yml
  format: yaml
  label: Fantasize Fare Index API
  slug: fantasize-net-fare-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-fare-index-api-openapi.yml
- filename: fantasize-net-get-cruise-api-openapi.yml
  format: yaml
  label: Fantasize Get Cruise API
  slug: fantasize-net-get-cruise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-get-cruise-api-openapi.yml
- filename: fantasize-net-last-minute-cruise-deals-api-openapi.yml
  format: yaml
  label: Fantasize Last Minute Cruise Deals API
  slug: fantasize-net-last-minute-cruise-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-last-minute-cruise-deals-api-openapi.yml
- filename: fantasize-net-port-guide-api-openapi.yml
  format: yaml
  label: Fantasize Port Guide API
  slug: fantasize-net-port-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-port-guide-api-openapi.yml
- filename: fantasize-net-report-problem-api-openapi.yml
  format: yaml
  label: Fantasize Report Problem API
  slug: fantasize-net-report-problem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-report-problem-api-openapi.yml
- filename: fantasize-net-request-trip-help-api-openapi.yml
  format: yaml
  label: Fantasize Request Trip Help API
  slug: fantasize-net-request-trip-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-request-trip-help-api-openapi.yml
- filename: fantasize-net-search-cruises-api-openapi.yml
  format: yaml
  label: Fantasize Search Cruises API
  slug: fantasize-net-search-cruises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-search-cruises-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fantasize.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 07:23:43 2027 GMT
  host: fantasize.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fantasize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fantasize, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fantasize
provider_slug: fantasize-net
slug: fantasize-net-domain-security
source_filename: fantasize-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fantasize.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:23:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fantasize.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fantasize-net/security/fantasize-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cruises
- Last-Minute Deals
- Travel Intelligence
---
