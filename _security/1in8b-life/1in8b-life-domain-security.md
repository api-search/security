---
api_specs:
- filename: 1in8b-life-1in8b-engine-api-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion 1in8b Engine API
  slug: 1in8b-life-1in8b-engine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-1in8b-engine-api-api-openapi.yml
- filename: 1in8b-life-causes-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Causes API
  slug: 1in8b-life-causes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-causes-api-openapi.yml
- filename: 1in8b-life-countries-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Countries API
  slug: 1in8b-life-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-countries-api-openapi.yml
- filename: 1in8b-life-groups-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Groups API
  slug: 1in8b-life-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-groups-api-openapi.yml
- filename: 1in8b-life-jobs-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Jobs API
  slug: 1in8b-life-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-jobs-api-openapi.yml
- filename: 1in8b-life-life-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Life API
  slug: 1in8b-life-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-life-api-openapi.yml
- filename: 1in8b-life-lineage-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Lineage API
  slug: 1in8b-life-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-lineage-api-openapi.yml
- filename: 1in8b-life-live-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Live API
  slug: 1in8b-life-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-live-api-openapi.yml
- filename: 1in8b-life-person-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Person API
  slug: 1in8b-life-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-person-api-openapi.yml
- filename: 1in8b-life-simulate-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Simulate API
  slug: 1in8b-life-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-simulate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 1in8b.life
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 12:41:28 2027 GMT
  host: 1in8b.life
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
name: 1 in 8 Billion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1 in 8 Billion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 1 in 8 Billion
provider_slug: 1in8b-life
slug: 1in8b-life-domain-security
source_filename: 1in8b-life-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1in8b.life\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:41:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 1in8b.life\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1in8b-life/security/1in8b-life-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Simulation
- Games
- Demographics
- Education
- Research
- Statistics
- MCP
---
