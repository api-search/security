---
api_specs:
- filename: aquant-agent-data-api-openapi.yml
  format: yaml
  label: Aquant Agent Data API
  slug: aquant-agent-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-agent-data-api-openapi.yml
- filename: aquant-asset-location-api-openapi.yml
  format: yaml
  label: Aquant Asset Location API
  slug: aquant-asset-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-asset-location-api-openapi.yml
- filename: aquant-health-api-openapi.yml
  format: yaml
  label: Aquant Health API
  slug: aquant-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-health-api-openapi.yml
- filename: aquant-next-symptom-api-openapi.yml
  format: yaml
  label: Aquant Next Symptom API
  slug: aquant-next-symptom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-next-symptom-api-openapi.yml
- filename: aquant-observation-existence-api-openapi.yml
  format: yaml
  label: Aquant Observation Existence API
  slug: aquant-observation-existence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-observation-existence-api-openapi.yml
- filename: aquant-part-catalog-lookup-api-openapi.yml
  format: yaml
  label: Aquant Part Catalog Lookup API
  slug: aquant-part-catalog-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-part-catalog-lookup-api-openapi.yml
- filename: aquant-part-info-api-openapi.yml
  format: yaml
  label: Aquant Part Info API
  slug: aquant-part-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-part-info-api-openapi.yml
- filename: aquant-part-sources-api-openapi.yml
  format: yaml
  label: Aquant Part Sources API
  slug: aquant-part-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-part-sources-api-openapi.yml
- filename: aquant-preventive-maintenance-check-list-api-openapi.yml
  format: yaml
  label: Aquant Preventive Maintenance Check List API
  slug: aquant-preventive-maintenance-check-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-preventive-maintenance-check-list-api-openapi.yml
- filename: aquant-summary-report-api-openapi.yml
  format: yaml
  label: Aquant Summary Report API
  slug: aquant-summary-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-summary-report-api-openapi.yml
- filename: aquant-technician-proximity-api-openapi.yml
  format: yaml
  label: Aquant Technician Proximity API
  slug: aquant-technician-proximity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aquant/openapi/aquant-technician-proximity-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aquant.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 04:59:12 2027 GMT
  host: www.aquant.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 03:50:24 2027 GMT
  host: mcp.aquant.ai
  hsts: null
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
name: Aquant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aquant, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aquant
provider_slug: aquant
slug: aquant-domain-security
source_filename: aquant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aquant.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 04:59:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.aquant.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:50:24 2027 GMT\n  hsts: null\ndomains:\n- domain: aquant.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aquant/security/aquant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Field Service Management
- Service Management
- Manufacturing
- Medical Devices
- Industrial Equipment
- Knowledge Management
- Voice AI
- MCP
- Predictive Maintenance
---
