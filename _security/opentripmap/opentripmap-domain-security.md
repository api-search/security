---
api_specs:
- filename: opentripmap-object-properties-api-openapi.yml
  format: yaml
  label: OpenTripMap Object properties API
  slug: opentripmap-object-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentripmap/openapi/opentripmap-object-properties-api-openapi.yml
- filename: opentripmap-objects-list-api-openapi.yml
  format: yaml
  label: OpenTripMap Objects list API
  slug: opentripmap-objects-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentripmap/openapi/opentripmap-objects-list-api-openapi.yml
- filename: opentripmap-geographic-coordinates-of-populated-place-api-openapi.yml
  format: yaml
  label: OpenTripMap Geographic coordinates of populated place API
  slug: opentripmap-geographic-coordinates-of-populated-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentripmap/openapi/opentripmap-geographic-coordinates-of-populated-place-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: opentripmap.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: opentripmap.org
  spf: true
hosts:
- cert_expires: Jan 24 14:27:51 2027 GMT
  host: opentripmap.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Feb 14 07:54:44 2027 GMT
  host: dev.opentripmap.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 02:55:42 2027 GMT
  host: api.opentripmap.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenTripMap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTripMap, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OpenTripMap
provider_slug: opentripmap
slug: opentripmap-domain-security
source_filename: opentripmap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentripmap.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 14:27:51 2027 GMT\n  hsts: false\n- host: dev.opentripmap.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:54:44 2027 GMT\n  hsts: false\n- host: api.opentripmap.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 16 02:55:42 2027 GMT\n  hsts: null\ndomains:\n- domain: opentripmap.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: opentripmap.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentripmap/security/opentripmap-domain-security.yml
summary_line: TLSv1.2
tags:
- Travel
- Points of Interest
- POI
- Tourism
- Maps
- Geospatial
- OpenStreetMap
- Wikipedia
- Attractions
- Restaurant
- Hotels
- Museums
- REST API
---
