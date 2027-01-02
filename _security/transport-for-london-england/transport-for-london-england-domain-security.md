---
api_specs:
- filename: transport-for-london-england-accidentstats-api-openapi.yml
  format: yaml
  label: Transport for London, England Accident Stats API
  slug: transport-for-london-england-accidentstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-accidentstats-api-openapi.yml
- filename: transport-for-london-england-airquality-api-openapi.yml
  format: yaml
  label: Transport for London, England Air Quality API
  slug: transport-for-london-england-airquality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-airquality-api-openapi.yml
- filename: transport-for-london-england-bikepoint-api-openapi.yml
  format: yaml
  label: Transport for London, England Bike Point API
  slug: transport-for-london-england-bikepoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-bikepoint-api-openapi.yml
- filename: transport-for-london-england-cabwise-api-openapi.yml
  format: yaml
  label: Transport for London, England Cabwise API
  slug: transport-for-london-england-cabwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-cabwise-api-openapi.yml
- filename: transport-for-london-england-journey-api-openapi.yml
  format: yaml
  label: Transport for London, England Journey API
  slug: transport-for-london-england-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-journey-api-openapi.yml
- filename: transport-for-london-england-line-api-openapi.yml
  format: yaml
  label: Transport for London, England Line API
  slug: transport-for-london-england-line-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-line-api-openapi.yml
- filename: transport-for-london-england-mode-api-openapi.yml
  format: yaml
  label: Transport for London, England Mode API
  slug: transport-for-london-england-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-mode-api-openapi.yml
- filename: transport-for-london-england-occupancy-api-openapi.yml
  format: yaml
  label: Transport for London, England Occupancy API
  slug: transport-for-london-england-occupancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-occupancy-api-openapi.yml
- filename: transport-for-london-england-place-api-openapi.yml
  format: yaml
  label: Transport for London, England Place API
  slug: transport-for-london-england-place-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-place-api-openapi.yml
- filename: transport-for-london-england-road-api-openapi.yml
  format: yaml
  label: Transport for London, England Road API
  slug: transport-for-london-england-road-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-road-api-openapi.yml
- filename: transport-for-london-england-search-api-openapi.yml
  format: yaml
  label: Transport for London, England Search API
  slug: transport-for-london-england-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-search-api-openapi.yml
- filename: transport-for-london-england-stoppoint-api-openapi.yml
  format: yaml
  label: Transport for London, England Stop Point API
  slug: transport-for-london-england-stoppoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-stoppoint-api-openapi.yml
- filename: transport-for-london-england-traveltime-api-openapi.yml
  format: yaml
  label: Transport for London, England Travel Time API
  slug: transport-for-london-england-traveltime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-traveltime-api-openapi.yml
- filename: transport-for-london-england-vehicle-api-openapi.yml
  format: yaml
  label: Transport for London, England Vehicle API
  slug: transport-for-london-england-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-london-england/openapi/transport-for-london-england-vehicle-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tfl.gov.uk
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 16:07:05 2027 GMT
  host: api.tfl.gov.uk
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transport for London, England Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transport for London, England, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Transport for London, England
provider_slug: transport-for-london-england
slug: transport-for-london-england-domain-security
source_filename: transport-for-london-england-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.tfl.gov.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:07:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tfl.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transport-for-london-england/security/transport-for-london-england-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Transportation
- Public APIs
---
