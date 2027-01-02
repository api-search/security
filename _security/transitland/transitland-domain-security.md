---
api_specs:
- filename: transitland-agencies-api-openapi.yml
  format: yaml
  label: TransitLand Agencies API
  slug: transitland-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-agencies-api-openapi.yml
- filename: transitland-feed-versions-api-openapi.yml
  format: yaml
  label: TransitLand Feed Versions API
  slug: transitland-feed-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-feed-versions-api-openapi.yml
- filename: transitland-feeds-api-openapi.yml
  format: yaml
  label: TransitLand Feeds API
  slug: transitland-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-feeds-api-openapi.yml
- filename: transitland-onestop-id-api-openapi.yml
  format: yaml
  label: TransitLand Onestop Id API
  slug: transitland-onestop-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-onestop-id-api-openapi.yml
- filename: transitland-operators-api-openapi.yml
  format: yaml
  label: TransitLand Operators API
  slug: transitland-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-operators-api-openapi.yml
- filename: transitland-routes-api-openapi.yml
  format: yaml
  label: TransitLand Routes API
  slug: transitland-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-routes-api-openapi.yml
- filename: transitland-stops-api-openapi.yml
  format: yaml
  label: TransitLand Stops API
  slug: transitland-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-stops-api-openapi.yml
- filename: transitland-street-routing-api-openapi.yml
  format: yaml
  label: TransitLand Street routing API
  slug: transitland-street-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-street-routing-api-openapi.yml
- filename: transitland-transit-routing-api-openapi.yml
  format: yaml
  label: TransitLand Transit routing API
  slug: transitland-transit-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transitland/openapi/transitland-transit-routing-api-openapi.yml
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
  domain: transit.land
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  8 17:19:30 2027 GMT
  host: www.transit.land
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
- cert_expires: Feb 24 00:12:27 2027 GMT
  host: transit.land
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TransitLand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TransitLand, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TransitLand
provider_slug: transitland
slug: transitland-domain-security
source_filename: transitland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.transit.land\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:19:30 2027 GMT\n  hsts: false\n- host: transit.land\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:12:27 2027 GMT\n  hsts: false\ndomains:\n- domain: transit.land\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transitland/security/transitland-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Transportation
- Public APIs
- Transit
- GTFS
- Open Data
- Routing
- Geospatial
---
