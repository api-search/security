---
api_specs:
- filename: tenna-systems-aois-api-openapi.yml
  format: yaml
  label: Tenna Systems AOIs API
  slug: tenna-systems-aois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-aois-api-openapi.yml
- filename: tenna-systems-auth-api-openapi.yml
  format: yaml
  label: Tenna Systems Auth API
  slug: tenna-systems-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-auth-api-openapi.yml
- filename: tenna-systems-coverage-api-openapi.yml
  format: yaml
  label: Tenna Systems Coverage API
  slug: tenna-systems-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-coverage-api-openapi.yml
- filename: tenna-systems-geolocations-api-openapi.yml
  format: yaml
  label: Tenna Systems Geolocations API
  slug: tenna-systems-geolocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-geolocations-api-openapi.yml
- filename: tenna-systems-jams-api-openapi.yml
  format: yaml
  label: Tenna Systems Jams API
  slug: tenna-systems-jams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-jams-api-openapi.yml
- filename: tenna-systems-notams-api-openapi.yml
  format: yaml
  label: Tenna Systems NOTAMs API
  slug: tenna-systems-notams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-notams-api-openapi.yml
- filename: tenna-systems-spoofs-api-openapi.yml
  format: yaml
  label: Tenna Systems Spoofs API
  slug: tenna-systems-spoofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-spoofs-api-openapi.yml
- filename: tenna-systems-realtime-api-openapi.yml
  format: yaml
  label: Tenna Systems Realtime API
  slug: tenna-systems-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenna-systems/openapi/tenna-systems-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tennasys.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 18 13:34:15 2027 GMT
  host: tennasys.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tenna Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenna Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tenna Systems
provider_slug: tenna-systems
slug: tenna-systems-domain-security
source_filename: tenna-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tennasys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:34:15 2027 GMT\n  hsts: false\ndomains:\n- domain: tennasys.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenna-systems/security/tenna-systems-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- GNSS Interference
- GPS Jamming
- Spoofing Detection
- Electromagnetic Spectrum
- Defense
- Geospatial
- Signals Intelligence
---
