---
api_specs:
- filename: auto-dev-financial-calculations-api-openapi.yml
  format: yaml
  label: Auto.dev Financial Calculations API
  slug: auto-dev-financial-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-financial-calculations-api-openapi.yml
- filename: auto-dev-pricing-incentives-api-openapi.yml
  format: yaml
  label: Auto.dev Pricing & Incentives API
  slug: auto-dev-pricing-incentives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-pricing-incentives-api-openapi.yml
- filename: auto-dev-safety-recalls-api-openapi.yml
  format: yaml
  label: Auto.dev Safety & Recalls API
  slug: auto-dev-safety-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-safety-recalls-api-openapi.yml
- filename: auto-dev-vehicle-information-api-openapi.yml
  format: yaml
  label: Auto.dev Vehicle Information API
  slug: auto-dev-vehicle-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-vehicle-information-api-openapi.yml
- filename: auto-dev-vehicle-listings-api-openapi.yml
  format: yaml
  label: Auto.dev Vehicle Listings API
  slug: auto-dev-vehicle-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-vehicle-listings-api-openapi.yml
- filename: auto-dev-vehicle-lookup-api-openapi.yml
  format: yaml
  label: Auto.dev Vehicle Lookup API
  slug: auto-dev-vehicle-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-vehicle-lookup-api-openapi.yml
- filename: auto-dev-dealers-api-openapi.yml
  format: yaml
  label: Auto.dev Dealers API
  slug: auto-dev-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-dealers-api-openapi.yml
- filename: auto-dev-listings-api-openapi.yml
  format: yaml
  label: Auto.dev Listings API
  slug: auto-dev-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-listings-api-openapi.yml
- filename: auto-dev-market-value-api-openapi.yml
  format: yaml
  label: Auto.dev Market Value API
  slug: auto-dev-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-market-value-api-openapi.yml
- filename: auto-dev-recalls-api-openapi.yml
  format: yaml
  label: Auto.dev Recalls API
  slug: auto-dev-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-recalls-api-openapi.yml
- filename: auto-dev-vin-decoding-api-openapi.yml
  format: yaml
  label: Auto.dev VIN Decoding API
  slug: auto-dev-vin-decoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/auto-dev/openapi/auto-dev-vin-decoding-api-openapi.yml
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
  domain: auto.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 18:13:12 2027 GMT
  host: www.auto.dev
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
- cert_expires: Feb 21 18:13:12 2027 GMT
  host: docs.auto.dev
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
- cert_expires: Feb 21 18:13:12 2027 GMT
  host: api.auto.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Auto.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Auto.dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Auto.dev
provider_slug: auto-dev
slug: auto-dev-domain-security
source_filename: auto-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.auto.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.auto.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:13:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.auto.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:13:12 2027 GMT\n  hsts: false\ndomains:\n- domain: auto.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/auto-dev/security/auto-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Vehicle Listings
- Recalls
---
