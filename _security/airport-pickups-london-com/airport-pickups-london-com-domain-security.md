---
api_specs:
- filename: airport-pickups-london-com-amend-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Amend Booking API
  slug: airport-pickups-london-com-amend-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-amend-booking-api-openapi.yml
- filename: airport-pickups-london-com-book-api-openapi.yml
  format: yaml
  label: Airport Pickups London Book API
  slug: airport-pickups-london-com-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-book-api-openapi.yml
- filename: airport-pickups-london-com-cancel-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Cancel Booking API
  slug: airport-pickups-london-com-cancel-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-cancel-booking-api-openapi.yml
- filename: airport-pickups-london-com-lookup-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Lookup Booking API
  slug: airport-pickups-london-com-lookup-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-lookup-booking-api-openapi.yml
- filename: airport-pickups-london-com-quote-api-openapi.yml
  format: yaml
  label: Airport Pickups London Quote API
  slug: airport-pickups-london-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-quote-api-openapi.yml
- filename: airport-pickups-london-com-track-api-openapi.yml
  format: yaml
  label: Airport Pickups London Track API
  slug: airport-pickups-london-com-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-track-api-openapi.yml
- filename: airport-pickups-london-com-validate-flight-api-openapi.yml
  format: yaml
  label: Airport Pickups London Validate Flight API
  slug: airport-pickups-london-com-validate-flight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-validate-flight-api-openapi.yml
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
  domain: airport-pickups-london.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  4 03:37:51 2027 GMT
  host: airport-pickups-london.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 03:37:51 2027 GMT
  host: mcp.airport-pickups-london.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Airport Pickups London Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airport Pickups London, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Airport Pickups London
provider_slug: airport-pickups-london-com
slug: airport-pickups-london-com-domain-security
source_filename: airport-pickups-london-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airport-pickups-london.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:37:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.airport-pickups-london.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:37:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: airport-pickups-london.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/airport-pickups-london-com/security/airport-pickups-london-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Airport
- Transport
- Taxi
- London
---
