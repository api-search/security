---
api_specs:
- filename: aviationstack-aircraft-types-api-openapi.yml
  format: yaml
  label: Aviationstack Aircraft Types API
  slug: aviationstack-aircraft-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-aircraft-types-api-openapi.yml
- filename: aviationstack-airlines-api-openapi.yml
  format: yaml
  label: Aviationstack Airlines API
  slug: aviationstack-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-airlines-api-openapi.yml
- filename: aviationstack-airplanes-api-openapi.yml
  format: yaml
  label: Aviationstack Airplanes API
  slug: aviationstack-airplanes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-airplanes-api-openapi.yml
- filename: aviationstack-airports-api-openapi.yml
  format: yaml
  label: Aviationstack Airports API
  slug: aviationstack-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-airports-api-openapi.yml
- filename: aviationstack-cities-api-openapi.yml
  format: yaml
  label: Aviationstack Cities API
  slug: aviationstack-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-cities-api-openapi.yml
- filename: aviationstack-countries-api-openapi.yml
  format: yaml
  label: Aviationstack Countries API
  slug: aviationstack-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-countries-api-openapi.yml
- filename: aviationstack-flights-api-openapi.yml
  format: yaml
  label: Aviationstack Flights API
  slug: aviationstack-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-flights-api-openapi.yml
- filename: aviationstack-flightsfuture-api-openapi.yml
  format: yaml
  label: Aviationstack FlightsFuture API
  slug: aviationstack-flightsfuture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-flightsfuture-api-openapi.yml
- filename: aviationstack-routes-api-openapi.yml
  format: yaml
  label: Aviationstack Routes API
  slug: aviationstack-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-routes-api-openapi.yml
- filename: aviationstack-taxes-api-openapi.yml
  format: yaml
  label: Aviationstack Taxes API
  slug: aviationstack-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-taxes-api-openapi.yml
- filename: aviationstack-timetable-api-openapi.yml
  format: yaml
  label: Aviationstack Timetable API
  slug: aviationstack-timetable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationstack/openapi/aviationstack-timetable-api-openapi.yml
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
  domain: aviationstack.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  3 08:42:05 2027 GMT
  host: www.aviationstack.com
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
- cert_expires: Feb  3 08:42:05 2027 GMT
  host: aviationstack.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aviationstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aviationstack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aviationstack
provider_slug: aviationstack
slug: aviationstack-domain-security
source_filename: aviationstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aviationstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aviationstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aviationstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aviationstack/security/aviationstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Airlines
- Airports
- Aviation
- Flights
- Real-Time
---
