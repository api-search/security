---
api_specs:
- filename: flightlabs-aircraft-api-openapi.yml
  format: yaml
  label: FlightLabs Aircraft API
  slug: flightlabs-aircraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-aircraft-api-openapi.yml
- filename: flightlabs-airlines-api-openapi.yml
  format: yaml
  label: FlightLabs Airlines API
  slug: flightlabs-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-airlines-api-openapi.yml
- filename: flightlabs-airports-api-openapi.yml
  format: yaml
  label: FlightLabs Airports API
  slug: flightlabs-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-airports-api-openapi.yml
- filename: flightlabs-flights-api-openapi.yml
  format: yaml
  label: FlightLabs Flights API
  slug: flightlabs-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-flights-api-openapi.yml
- filename: flightlabs-geography-api-openapi.yml
  format: yaml
  label: FlightLabs Geography API
  slug: flightlabs-geography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-geography-api-openapi.yml
- filename: flightlabs-pricing-api-openapi.yml
  format: yaml
  label: FlightLabs Pricing API
  slug: flightlabs-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-pricing-api-openapi.yml
- filename: flightlabs-routes-api-openapi.yml
  format: yaml
  label: FlightLabs Routes API
  slug: flightlabs-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightlabs/openapi/flightlabs-routes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.goflightlabs.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: goflightlabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 03:58:04 2027 GMT
  host: www.goflightlabs.com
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
- cert_expires: Feb  8 03:58:04 2027 GMT
  host: app.goflightlabs.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FlightLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlightLabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FlightLabs
provider_slug: flightlabs
slug: flightlabs-domain-security
source_filename: flightlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goflightlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:58:04 2027 GMT\n  hsts: false\n- host: app.goflightlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:58:04 2027 GMT\n  hsts: false\ndomains:\n- domain: goflightlabs.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.goflightlabs.com\n      alpn:\n     \
  \ - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/flightlabs/security/flightlabs-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Aviation
- Flights
- Airlines
- Airports
- Flight Tracking
- Travel
- Real-Time Data
---
