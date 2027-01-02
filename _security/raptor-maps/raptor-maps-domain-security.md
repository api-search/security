---
api_specs:
- filename: raptor-maps-anomalies-api-openapi.yml
  format: yaml
  label: Raptor Maps Anomalies API
  slug: raptor-maps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-anomalies-api-openapi.yml
- filename: raptor-maps-control-centers-api-openapi.yml
  format: yaml
  label: Raptor Maps Control Centers API
  slug: raptor-maps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-control-centers-api-openapi.yml
- filename: raptor-maps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Assets API
  slug: raptor-maps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-assets-api-openapi.yml
- filename: raptor-maps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Systems API
  slug: raptor-maps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-systems-api-openapi.yml
- filename: raptor-maps-data-upload-api-openapi.yml
  format: yaml
  label: Raptor Maps Data Upload API
  slug: raptor-maps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-data-upload-api-openapi.yml
- filename: raptor-maps-facilities-api-openapi.yml
  format: yaml
  label: Raptor Maps Facilities API
  slug: raptor-maps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-facilities-api-openapi.yml
- filename: raptor-maps-file-exports-api-openapi.yml
  format: yaml
  label: Raptor Maps File Exports API
  slug: raptor-maps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-file-exports-api-openapi.yml
- filename: raptor-maps-ingestor-api-openapi.yml
  format: yaml
  label: Raptor Maps Ingestor API
  slug: raptor-maps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-ingestor-api-openapi.yml
- filename: raptor-maps-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Inspections API
  slug: raptor-maps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-inspections-api-openapi.yml
- filename: raptor-maps-oauth-api-openapi.yml
  format: yaml
  label: Raptor Maps OAuth API
  slug: raptor-maps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-oauth-api-openapi.yml
- filename: raptor-maps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptor Maps Physical Areas API
  slug: raptor-maps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-physical-areas-api-openapi.yml
- filename: raptor-maps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Farms API
  slug: raptor-maps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-farms-api-openapi.yml
- filename: raptor-maps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Inspections API
  slug: raptor-maps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-inspections-api-openapi.yml
- filename: raptor-maps-upload-session-api-openapi.yml
  format: yaml
  label: Raptor Maps Upload Session API
  slug: raptor-maps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-upload-session-api-openapi.yml
- filename: raptor-maps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Order Tasks API
  slug: raptor-maps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-order-tasks-api-openapi.yml
- filename: raptor-maps-work-orders-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Orders API
  slug: raptor-maps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: raptormaps.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - miro
hosts:
- cert_expires: Feb 25 17:44:45 2027 GMT
  host: www.raptormaps.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Raptor Maps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raptor Maps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Raptor Maps
provider_slug: raptor-maps
slug: raptor-maps-domain-security
source_filename: raptor-maps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.raptormaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: raptormaps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raptor-maps/security/raptor-maps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Solar
- Renewable Energy
- Asset Management
- Drones
- Geospatial
- Inspection
- NERC CIP
- Compliance
---
