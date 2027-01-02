---
api_specs:
- filename: realping-tw-account-api-openapi.yml
  format: yaml
  label: RealPing Account API
  slug: realping-tw-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-account-api-openapi.yml
- filename: realping-tw-address-api-openapi.yml
  format: yaml
  label: RealPing Address API
  slug: realping-tw-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-address-api-openapi.yml
- filename: realping-tw-area-stats-api-openapi.yml
  format: yaml
  label: RealPing Area Stats API
  slug: realping-tw-area-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-area-stats-api-openapi.yml
- filename: realping-tw-billing-api-openapi.yml
  format: yaml
  label: RealPing Billing API
  slug: realping-tw-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-billing-api-openapi.yml
- filename: realping-tw-building-api-openapi.yml
  format: yaml
  label: RealPing Building API
  slug: realping-tw-building-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-building-api-openapi.yml
- filename: realping-tw-comps-estimate-api-openapi.yml
  format: yaml
  label: RealPing Comps Estimate API
  slug: realping-tw-comps-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-comps-estimate-api-openapi.yml
- filename: realping-tw-health-api-openapi.yml
  format: yaml
  label: RealPing Health API
  slug: realping-tw-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-health-api-openapi.yml
- filename: realping-tw-listings-api-openapi.yml
  format: yaml
  label: RealPing Listings API
  slug: realping-tw-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-listings-api-openapi.yml
- filename: realping-tw-parking-api-openapi.yml
  format: yaml
  label: RealPing Parking API
  slug: realping-tw-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-parking-api-openapi.yml
- filename: realping-tw-rent-yield-api-openapi.yml
  format: yaml
  label: RealPing Rent Yield API
  slug: realping-tw-rent-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-rent-yield-api-openapi.yml
- filename: realping-tw-signup-api-openapi.yml
  format: yaml
  label: RealPing Signup API
  slug: realping-tw-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-signup-api-openapi.yml
- filename: realping-tw-transactions-api-openapi.yml
  format: yaml
  label: RealPing Transactions API
  slug: realping-tw-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-transactions-api-openapi.yml
- filename: realping-tw-usage-api-openapi.yml
  format: yaml
  label: RealPing Usage API
  slug: realping-tw-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-usage-api-openapi.yml
- filename: realping-tw-value-check-api-openapi.yml
  format: yaml
  label: RealPing Value Check API
  slug: realping-tw-value-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-value-check-api-openapi.yml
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
  domain: realping.tw
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 01:00:49 2027 GMT
  host: realping.tw
  hsts: null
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
- cert_expires: Mar  3 09:40:28 2027 GMT
  host: api.realping.tw
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RealPing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RealPing, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: RealPing
provider_slug: realping-tw
slug: realping-tw-domain-security
source_filename: realping-tw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realping.tw\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:00:49 2027 GMT\n  hsts: null\n- host: api.realping.tw\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 09:40:28 2027 GMT\n  hsts: null\ndomains:\n- domain: realping.tw\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realping-tw/security/realping-tw-domain-security.yml
summary_line: TLSv1.3
tags:
- Real Estate
- Data
- Taiwan
- Open Data
---
