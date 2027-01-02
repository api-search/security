---
api_specs:
- filename: flightfinder-aircraft-api-openapi.yml
  format: yaml
  label: FlightFinder Aircraft API
  slug: flightfinder-aircraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-aircraft-api-openapi.yml
- filename: flightfinder-airports-api-openapi.yml
  format: yaml
  label: FlightFinder Airports API
  slug: flightfinder-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-airports-api-openapi.yml
- filename: flightfinder-drone-sightings-api-openapi.yml
  format: yaml
  label: FlightFinder Drone Sightings API
  slug: flightfinder-drone-sightings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-drone-sightings-api-openapi.yml
- filename: flightfinder-events-api-openapi.yml
  format: yaml
  label: FlightFinder Events API
  slug: flightfinder-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-events-api-openapi.yml
- filename: flightfinder-keys-api-openapi.yml
  format: yaml
  label: FlightFinder Keys API
  slug: flightfinder-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-keys-api-openapi.yml
- filename: flightfinder-laser-strikes-api-openapi.yml
  format: yaml
  label: FlightFinder Laser Strikes API
  slug: flightfinder-laser-strikes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-laser-strikes-api-openapi.yml
- filename: flightfinder-narratives-api-openapi.yml
  format: yaml
  label: FlightFinder Narratives API
  slug: flightfinder-narratives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-narratives-api-openapi.yml
- filename: flightfinder-ping-api-openapi.yml
  format: yaml
  label: FlightFinder Ping API
  slug: flightfinder-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-ping-api-openapi.yml
- filename: flightfinder-sources-api-openapi.yml
  format: yaml
  label: FlightFinder Sources API
  slug: flightfinder-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-sources-api-openapi.yml
- filename: flightfinder-wildlife-strikes-api-openapi.yml
  format: yaml
  label: FlightFinder Wildlife Strikes API
  slug: flightfinder-wildlife-strikes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightfinder/openapi/flightfinder-wildlife-strikes-api-openapi.yml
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
  domain: himaxym.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 10:00:08 2027 GMT
  host: www.himaxym.com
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
- cert_expires: Feb 12 10:00:08 2027 GMT
  host: himaxym.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FlightFinder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlightFinder, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FlightFinder
provider_slug: flightfinder
slug: flightfinder-domain-security
source_filename: flightfinder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.himaxym.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:00:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: himaxym.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:00:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: himaxym.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flightfinder/security/flightfinder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aviation
- Aviation Safety
- Accident Data
- Open Data
- Public Domain
- Transportation
- Government Data
- Research
- Reference Data
---
