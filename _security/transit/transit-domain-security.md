---
api_specs:
- filename: transit-alerts-api-openapi.yml
  format: yaml
  label: Transit Alerts API
  slug: transit-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-alerts-api-openapi.yml
- filename: transit-departures-api-openapi.yml
  format: yaml
  label: Transit Departures API
  slug: transit-departures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-departures-api-openapi.yml
- filename: transit-mobility-api-openapi.yml
  format: yaml
  label: Transit Mobility API
  slug: transit-mobility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-mobility-api-openapi.yml
- filename: transit-networks-api-openapi.yml
  format: yaml
  label: Transit Networks API
  slug: transit-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-networks-api-openapi.yml
- filename: transit-routes-api-openapi.yml
  format: yaml
  label: Transit Routes API
  slug: transit-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-routes-api-openapi.yml
- filename: transit-stops-api-openapi.yml
  format: yaml
  label: Transit Stops API
  slug: transit-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-stops-api-openapi.yml
- filename: transit-trips-api-openapi.yml
  format: yaml
  label: Transit Trips API
  slug: transit-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-trips-api-openapi.yml
- filename: transit-locations-api-openapi.yml
  format: yaml
  label: Transit Locations API
  slug: transit-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-locations-api-openapi.yml
- filename: transit-nearby-routes-api-openapi.yml
  format: yaml
  label: Transit Nearby Routes API
  slug: transit-nearby-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-nearby-routes-api-openapi.yml
- filename: transit-nearby-stops-api-openapi.yml
  format: yaml
  label: Transit Nearby Stops API
  slug: transit-nearby-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-nearby-stops-api-openapi.yml
- filename: transit-route-details-api-openapi.yml
  format: yaml
  label: Transit Route Details API
  slug: transit-route-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-route-details-api-openapi.yml
- filename: transit-service-alerts-api-openapi.yml
  format: yaml
  label: Transit Service Alerts API
  slug: transit-service-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-service-alerts-api-openapi.yml
- filename: transit-trip-planning-api-openapi.yml
  format: yaml
  label: Transit Trip Planning API
  slug: transit-trip-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-trip-planning-api-openapi.yml
- filename: transit-v4-api-openapi.yml
  format: yaml
  label: Transit API v4
  slug: transit-api-v4
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit/openapi/transit-v4-api-openapi.yml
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
  domain: transitapp.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb 11 02:33:53 2027 GMT
  host: transitapp.com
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
- cert_expires: Jan 26 20:32:48 2027 GMT
  host: api-doc.transitapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 08:27:17 2027 GMT
  host: external.transitapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Transit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Transit
provider_slug: transit
slug: transit-domain-security
source_filename: transit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transitapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:33:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-doc.transitapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:32:48 2027 GMT\n  hsts: false\n- host: external.transitapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 08:27:17 2027 GMT\n  hsts: null\ndomains:\n- domain: transitapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transit/security/transit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transit
- Public Transit
- Real-Time
- Trip Planning
- Multi-Modal
- GTFS
- GOFS
- Mobility
- Shared Mobility
---
