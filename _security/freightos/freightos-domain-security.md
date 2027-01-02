---
api_specs:
- filename: freightos-fax-airline-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airline Specific API
  slug: freightos-fax-airline-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airline-specific-api-openapi.yml
- filename: freightos-fax-airlines-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airlines Specific API
  slug: freightos-fax-airlines-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airlines-specific-api-openapi.yml
- filename: freightos-fax-api-openapi.yml
  format: yaml
  label: Freightos Fax API
  slug: freightos-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-api-openapi.yml
- filename: freightos-fax-apis-api-openapi.yml
  format: yaml
  label: Freightos FAX APIs API
  slug: freightos-fax-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-apis-api-openapi.yml
- filename: freightos-fbx-apis-api-openapi.yml
  format: yaml
  label: Freightos FBX APIs API
  slug: freightos-fbx-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fbx-apis-api-openapi.yml
- filename: freightos-market-updates-api-openapi.yml
  format: yaml
  label: Freightos Market Updates API
  slug: freightos-market-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-market-updates-api-openapi.yml
- filename: freightos-my-routes-api-openapi.yml
  format: yaml
  label: Freightos MY ROUTES API
  slug: freightos-my-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-my-routes-api-openapi.yml
- filename: freightos-price-forecast-api-openapi.yml
  format: yaml
  label: Freightos Price Forecast API
  slug: freightos-price-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-forecast-api-openapi.yml
- filename: freightos-price-stats-api-openapi.yml
  format: yaml
  label: Freightos Price Stats API
  slug: freightos-price-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-stats-api-openapi.yml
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
  domain: freightos.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 19 17:00:49 2027 GMT
  host: www.freightos.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 17:00:49 2027 GMT
  host: ship.freightos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 17:00:49 2027 GMT
  host: developers.freightos.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freightos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freightos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Freightos
provider_slug: freightos
slug: freightos-domain-security
source_filename: freightos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freightos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:00:49 2027 GMT\n  hsts: false\n- host: ship.freightos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.freightos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:00:49 2027 GMT\n  hsts: null\ndomains:\n- domain: freightos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freightos/security/freightos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Logistics
- Shipping
- Freight Marketplace
- Air Cargo
- Ocean Freight
- Rates
- Booking
---
