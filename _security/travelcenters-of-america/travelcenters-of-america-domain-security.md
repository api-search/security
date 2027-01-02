---
api_specs:
- filename: travelcenters-of-america-fuel-codes-api-openapi.yml
  format: yaml
  label: TravelCenters of America Fuel Codes API
  slug: travelcenters-of-america-fuel-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-fuel-codes-api-openapi.yml
- filename: travelcenters-of-america-locations-api-openapi.yml
  format: yaml
  label: TravelCenters of America Locations API
  slug: travelcenters-of-america-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-locations-api-openapi.yml
- filename: travelcenters-of-america-parking-api-openapi.yml
  format: yaml
  label: TravelCenters of America Parking API
  slug: travelcenters-of-america-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-parking-api-openapi.yml
- filename: travelcenters-of-america-pricing-api-openapi.yml
  format: yaml
  label: TravelCenters of America Pricing API
  slug: travelcenters-of-america-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-pricing-api-openapi.yml
- filename: travelcenters-of-america-showers-api-openapi.yml
  format: yaml
  label: TravelCenters of America Showers API
  slug: travelcenters-of-america-showers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-showers-api-openapi.yml
- filename: travelcenters-of-america-truck-service-api-openapi.yml
  format: yaml
  label: TravelCenters of America Truck Service API
  slug: travelcenters-of-america-truck-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelcenters-of-america/openapi/travelcenters-of-america-truck-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ta-petro.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accessta.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.ta-petro.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: developer.accessta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  8 00:07:15 2027 GMT
  host: api.accessta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TravelCenters of America Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelCenters of America, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TravelCenters of America
provider_slug: travelcenters-of-america
slug: travelcenters-of-america-domain-security
source_filename: travelcenters-of-america-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ta-petro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developer.accessta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.accessta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 00:07:15 2027 GMT\n  hsts: null\ndomains:\n- domain: ta-petro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: accessta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelcenters-of-america/security/travelcenters-of-america-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel Centers
- Truck Service
- Retail
- Fuel
- Location
- Trucking
- Fleet Management
- Fortune 500
---
