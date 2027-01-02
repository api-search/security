---
api_specs:
- filename: travelkit-dev-airwallex-issuing-api-api-openapi.yml
  format: yaml
  label: TravelKit Airwallex Issuing API
  slug: travelkit-dev-airwallex-issuing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-airwallex-issuing-api-api-openapi.yml
- filename: travelkit-dev-apaleo-pms-api-api-openapi.yml
  format: yaml
  label: TravelKit Apaleo PMS API
  slug: travelkit-dev-apaleo-pms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-apaleo-pms-api-api-openapi.yml
- filename: travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
  format: yaml
  label: TravelKit Avis Budget Group Cars API
  slug: travelkit-dev-avis-budget-group-cars-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-avis-budget-group-cars-api-api-openapi.yml
- filename: travelkit-dev-booking-com-demand-api-api-openapi.yml
  format: yaml
  label: TravelKit Booking.com Demand API
  slug: travelkit-dev-booking-com-demand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-booking-com-demand-api-api-openapi.yml
- filename: travelkit-dev-catalog-api-openapi.yml
  format: yaml
  label: TravelKit Catalog API
  slug: travelkit-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-catalog-api-openapi.yml
- filename: travelkit-dev-duffel-air-api-api-openapi.yml
  format: yaml
  label: TravelKit Duffel Air API
  slug: travelkit-dev-duffel-air-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-duffel-air-api-api-openapi.yml
- filename: travelkit-dev-expedia-group-rapid-api-api-openapi.yml
  format: yaml
  label: TravelKit Expedia Group Rapid API
  slug: travelkit-dev-expedia-group-rapid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-expedia-group-rapid-api-api-openapi.yml
- filename: travelkit-dev-getyourguide-partner-api-api-openapi.yml
  format: yaml
  label: TravelKit GetYourGuide Partner API
  slug: travelkit-dev-getyourguide-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-getyourguide-partner-api-api-openapi.yml
- filename: travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
  format: yaml
  label: TravelKit Hotelbeds Hotel API
  slug: travelkit-dev-hotelbeds-hotel-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-hotelbeds-hotel-api-api-openapi.yml
- filename: travelkit-dev-platform-discovery-api-openapi.yml
  format: yaml
  label: TravelKit Platform Discovery API
  slug: travelkit-dev-platform-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-platform-discovery-api-openapi.yml
- filename: travelkit-dev-rail-europe-era-api-api-openapi.yml
  format: yaml
  label: TravelKit Rail Europe ERA API
  slug: travelkit-dev-rail-europe-era-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-rail-europe-era-api-api-openapi.yml
- filename: travelkit-dev-records-api-openapi.yml
  format: yaml
  label: TravelKit Records API
  slug: travelkit-dev-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-records-api-openapi.yml
- filename: travelkit-dev-schemas-api-openapi.yml
  format: yaml
  label: TravelKit Schemas API
  slug: travelkit-dev-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-schemas-api-openapi.yml
- filename: travelkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: TravelKit Webhooks API
  slug: travelkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelkit-dev/openapi/travelkit-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: travelkit.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 16:04:26 2027 GMT
  host: travelkit.dev
  hsts: true
  hsts_max_age: 31536000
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
name: TravelKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TravelKit
provider_slug: travelkit-dev
slug: travelkit-dev-domain-security
source_filename: travelkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: travelkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:04:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: travelkit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelkit-dev/security/travelkit-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- MCP
- AI Agents
- Agent Skills
- API Catalog
- Sandbox
- Airports
- Open Source
---
