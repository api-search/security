---
api_specs:
- filename: bird-rides-discovery-api-openapi.yml
  format: yaml
  label: Bird Discovery API
  slug: bird-rides-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-discovery-api-openapi.yml
- filename: bird-rides-geofencing-api-openapi.yml
  format: yaml
  label: Bird Geofencing API
  slug: bird-rides-geofencing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-geofencing-api-openapi.yml
- filename: bird-rides-pricing-api-openapi.yml
  format: yaml
  label: Bird Pricing API
  slug: bird-rides-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-pricing-api-openapi.yml
- filename: bird-rides-realtime-api-openapi.yml
  format: yaml
  label: Bird Realtime API
  slug: bird-rides-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-realtime-api-openapi.yml
- filename: bird-rides-stations-api-openapi.yml
  format: yaml
  label: Bird Stations API
  slug: bird-rides-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-stations-api-openapi.yml
- filename: bird-rides-system-api-openapi.yml
  format: yaml
  label: Bird System API
  slug: bird-rides-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-system-api-openapi.yml
- filename: bird-rides-vehicles-api-openapi.yml
  format: yaml
  label: Bird Vehicles API
  slug: bird-rides-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bird-rides/openapi/bird-rides-vehicles-api-openapi.yml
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
  domain: bird.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: birdapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 20:27:12 2027 GMT
  host: www.bird.co
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 27 11:00:24 2027 GMT
  host: city-data.bird.co
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 27 11:00:24 2027 GMT
  host: api.birdapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bird Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bird, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bird
provider_slug: bird-rides
slug: bird-rides-domain-security
source_filename: bird-rides-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bird.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:27:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: city-data.bird.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 11:00:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.birdapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 11:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: bird.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: birdapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bird-rides/security/bird-rides-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Micromobility
- Shared Mobility
- Electric Scooters
- E-Scooter
- E-Bikes
- Bike Share
- Transportation
- Urban Mobility
- GBFS
- General Bikeshare Feed Specification
- Mobility Data Specification
- MDS
- Geofencing
- Cities
- Smart Cities
- Fleet Management
- Third Lane Mobility
- Mobility
---
