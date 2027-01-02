---
api_specs:
- filename: chicago-transit-authority-arrivals-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Arrivals API
  slug: chicago-transit-authority-arrivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-arrivals-api-openapi.yml
- filename: chicago-transit-authority-bulletins-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Bulletins API
  slug: chicago-transit-authority-bulletins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-bulletins-api-openapi.yml
- filename: chicago-transit-authority-follow-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Follow API
  slug: chicago-transit-authority-follow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-follow-api-openapi.yml
- filename: chicago-transit-authority-locations-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Locations API
  slug: chicago-transit-authority-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-locations-api-openapi.yml
- filename: chicago-transit-authority-predictions-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Predictions API
  slug: chicago-transit-authority-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-predictions-api-openapi.yml
- filename: chicago-transit-authority-routes-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Routes API
  slug: chicago-transit-authority-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-routes-api-openapi.yml
- filename: chicago-transit-authority-stops-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Stops API
  slug: chicago-transit-authority-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-stops-api-openapi.yml
- filename: chicago-transit-authority-system-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority System API
  slug: chicago-transit-authority-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-system-api-openapi.yml
- filename: chicago-transit-authority-vehicles-api-openapi.yml
  format: yaml
  label: Chicago Transit Authority Vehicles API
  slug: chicago-transit-authority-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chicago-transit-authority/openapi/chicago-transit-authority-vehicles-api-openapi.yml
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
  domain: transitchicago.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ctabustracker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 03:44:38 2027 GMT
  host: www.transitchicago.com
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
- cert_expires: Feb 12 21:02:10 2027 GMT
  host: lapi.transitchicago.com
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.ctabustracker.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chicago Transit Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chicago Transit Authority, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Chicago Transit Authority
provider_slug: chicago-transit-authority
slug: chicago-transit-authority-domain-security
source_filename: chicago-transit-authority-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.transitchicago.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:44:38 2027 GMT\n  hsts: false\n- host: lapi.transitchicago.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:02:10 2027 GMT\n  hsts: false\n- host: www.ctabustracker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: transitchicago.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ctabustracker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chicago-transit-authority/security/chicago-transit-authority-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Bus
- Bus Tracker
- Chicago
- CTA
- Customer Alerts
- GTFS
- L Train
- Open Data
- Public Transit
- Real-Time
- Trains
- Train Tracker
- Transit
- Transportation
---
