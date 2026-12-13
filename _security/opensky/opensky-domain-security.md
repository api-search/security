---
api_specs:
- filename: opensky-flights-api-openapi.yml
  format: yaml
  label: OpenSky Network Flights API
  slug: opensky-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-flights-api-openapi.yml
- filename: opensky-state-vectors-api-openapi.yml
  format: yaml
  label: OpenSky Network State Vectors API
  slug: opensky-state-vectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-state-vectors-api-openapi.yml
- filename: opensky-tracks-api-openapi.yml
  format: yaml
  label: OpenSky Network Tracks API
  slug: opensky-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-tracks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: opensky-network.org
  spf: true
hosts:
- cert_expires: Mar  3 08:08:31 2027 GMT
  host: opensky-network.org
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 07:38:48 2027 GMT
  host: trino.opensky-network.org
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenSky Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenSky Network, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenSky Network
provider_slug: opensky
slug: opensky-domain-security
source_filename: opensky-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opensky-network.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 08:08:31 2027 GMT\n  hsts: null\n- host: trino.opensky-network.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:38:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: opensky-network.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opensky/security/opensky-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aviation
- Flight Tracking
- ADS-B
- Aircraft
- Airport
- Real-Time
- Historical Data
---
