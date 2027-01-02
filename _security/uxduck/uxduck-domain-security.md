---
api_specs:
- filename: uxduck-accounts-api-openapi.yml
  format: yaml
  label: UXDuck Accounts API
  slug: uxduck-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-accounts-api-openapi.yml
- filename: uxduck-computers-api-openapi.yml
  format: yaml
  label: UXDuck Computers API
  slug: uxduck-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-computers-api-openapi.yml
- filename: uxduck-feedback-api-openapi.yml
  format: yaml
  label: UXDuck Feedback API
  slug: uxduck-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-feedback-api-openapi.yml
- filename: uxduck-flight-shares-api-openapi.yml
  format: yaml
  label: UXDuck Flight shares API
  slug: uxduck-flight-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-flight-shares-api-openapi.yml
- filename: uxduck-flights-api-openapi.yml
  format: yaml
  label: UXDuck Flights API
  slug: uxduck-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-flights-api-openapi.yml
- filename: uxduck-hosted-model-api-openapi.yml
  format: yaml
  label: UXDuck Hosted model API
  slug: uxduck-hosted-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-hosted-model-api-openapi.yml
- filename: uxduck-maps-api-openapi.yml
  format: yaml
  label: UXDuck Maps API
  slug: uxduck-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-maps-api-openapi.yml
- filename: uxduck-media-api-openapi.yml
  format: yaml
  label: UXDuck Media API
  slug: uxduck-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-media-api-openapi.yml
- filename: uxduck-places-api-openapi.yml
  format: yaml
  label: UXDuck Places API
  slug: uxduck-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-places-api-openapi.yml
- filename: uxduck-plugins-api-openapi.yml
  format: yaml
  label: UXDuck Plugins API
  slug: uxduck-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-plugins-api-openapi.yml
- filename: uxduck-service-api-openapi.yml
  format: yaml
  label: UXDuck Service API
  slug: uxduck-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-service-api-openapi.yml
- filename: uxduck-shared-conversations-api-openapi.yml
  format: yaml
  label: UXDuck Shared conversations API
  slug: uxduck-shared-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-shared-conversations-api-openapi.yml
- filename: uxduck-simulation-api-openapi.yml
  format: yaml
  label: UXDuck Simulation API
  slug: uxduck-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-simulation-api-openapi.yml
- filename: uxduck-speech-api-openapi.yml
  format: yaml
  label: UXDuck Speech API
  slug: uxduck-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-speech-api-openapi.yml
- filename: uxduck-sync-api-openapi.yml
  format: yaml
  label: UXDuck Sync API
  slug: uxduck-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-sync-api-openapi.yml
- filename: uxduck-updates-api-openapi.yml
  format: yaml
  label: UXDuck Updates API
  slug: uxduck-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-updates-api-openapi.yml
- filename: uxduck-watch-links-api-openapi.yml
  format: yaml
  label: UXDuck Watch links API
  slug: uxduck-watch-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uxduck/openapi/uxduck-watch-links-api-openapi.yml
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
  domain: uxduck.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 18:59:04 2027 GMT
  host: uxduck.com
  hsts: true
  hsts_max_age: 2592000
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
name: UXDuck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UXDuck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UXDuck
provider_slug: uxduck
slug: uxduck-domain-security
source_filename: uxduck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uxduck.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:59:04 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: uxduck.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uxduck/security/uxduck-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Drones
- Ardu Pilot
- Ground Control Station
- Robotics
- Flight Testing
- Simulation
- MCP
- Developer Tools
---
