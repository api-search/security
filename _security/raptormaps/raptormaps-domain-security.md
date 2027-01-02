---
api_specs:
- filename: raptormaps-anomalies-api-openapi.yml
  format: yaml
  label: Raptormaps Anomalies API
  slug: raptormaps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-anomalies-api-openapi.yml
- filename: raptormaps-control-centers-api-openapi.yml
  format: yaml
  label: Raptormaps Control Centers API
  slug: raptormaps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-control-centers-api-openapi.yml
- filename: raptormaps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Assets API
  slug: raptormaps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-assets-api-openapi.yml
- filename: raptormaps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Systems API
  slug: raptormaps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-systems-api-openapi.yml
- filename: raptormaps-data-upload-api-openapi.yml
  format: yaml
  label: Raptormaps Data Upload API
  slug: raptormaps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-data-upload-api-openapi.yml
- filename: raptormaps-facilities-api-openapi.yml
  format: yaml
  label: Raptormaps Facilities API
  slug: raptormaps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-facilities-api-openapi.yml
- filename: raptormaps-file-exports-api-openapi.yml
  format: yaml
  label: Raptormaps File Exports API
  slug: raptormaps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-file-exports-api-openapi.yml
- filename: raptormaps-ingestor-api-openapi.yml
  format: yaml
  label: Raptormaps Ingestor API
  slug: raptormaps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-ingestor-api-openapi.yml
- filename: raptormaps-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Inspections API
  slug: raptormaps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-inspections-api-openapi.yml
- filename: raptormaps-oauth-api-openapi.yml
  format: yaml
  label: Raptormaps OAuth API
  slug: raptormaps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-oauth-api-openapi.yml
- filename: raptormaps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptormaps Physical Areas API
  slug: raptormaps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-physical-areas-api-openapi.yml
- filename: raptormaps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Farms API
  slug: raptormaps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-farms-api-openapi.yml
- filename: raptormaps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Inspections API
  slug: raptormaps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-inspections-api-openapi.yml
- filename: raptormaps-upload-session-api-openapi.yml
  format: yaml
  label: Raptormaps Upload Session API
  slug: raptormaps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-upload-session-api-openapi.yml
- filename: raptormaps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptormaps Work Order Tasks API
  slug: raptormaps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-order-tasks-api-openapi.yml
- filename: raptormaps-work-orders-api-openapi.yml
  format: yaml
  label: Raptormaps Work Orders API
  slug: raptormaps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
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
- cert_expires: Feb 15 14:03:08 2027 GMT
  host: raptormaps.com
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
name: Raptormaps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Raptormaps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Raptormaps
provider_slug: raptormaps
slug: raptormaps-domain-security
source_filename: raptormaps-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raptormaps.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:03:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: raptormaps.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raptormaps/security/raptormaps-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Solar
- Artificial Intelligence
- Drone
- Energy
---
