---
api_specs:
- filename: fleetai-com-account-api-openapi.yml
  format: yaml
  label: Fleet Account API
  slug: fleetai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-account-api-openapi.yml
- filename: fleetai-com-browsers-api-openapi.yml
  format: yaml
  label: Fleet Browsers API
  slug: fleetai-com-browsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-browsers-api-openapi.yml
- filename: fleetai-com-cost-attribution-api-openapi.yml
  format: yaml
  label: Fleet Cost Attribution API
  slug: fleetai-com-cost-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-cost-attribution-api-openapi.yml
- filename: fleetai-com-instances-api-openapi.yml
  format: yaml
  label: Fleet Instances API
  slug: fleetai-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-instances-api-openapi.yml
- filename: fleetai-com-jobs-api-openapi.yml
  format: yaml
  label: Fleet Jobs API
  slug: fleetai-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-jobs-api-openapi.yml
- filename: fleetai-com-matg-api-openapi.yml
  format: yaml
  label: Fleet Matg API
  slug: fleetai-com-matg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-matg-api-openapi.yml
- filename: fleetai-com-provenance-audits-api-openapi.yml
  format: yaml
  label: Fleet Provenance Audits API
  slug: fleetai-com-provenance-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-provenance-audits-api-openapi.yml
- filename: fleetai-com-seed-gen-api-openapi.yml
  format: yaml
  label: Fleet Seed Gen API
  slug: fleetai-com-seed-gen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-seed-gen-api-openapi.yml
- filename: fleetai-com-seeds-api-openapi.yml
  format: yaml
  label: Fleet Seeds API
  slug: fleetai-com-seeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-seeds-api-openapi.yml
- filename: fleetai-com-sessions-api-openapi.yml
  format: yaml
  label: Fleet Sessions API
  slug: fleetai-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-sessions-api-openapi.yml
- filename: fleetai-com-task-groups-api-openapi.yml
  format: yaml
  label: Fleet Task Groups API
  slug: fleetai-com-task-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-task-groups-api-openapi.yml
- filename: fleetai-com-tasks-api-openapi.yml
  format: yaml
  label: Fleet Tasks API
  slug: fleetai-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-tasks-api-openapi.yml
- filename: fleetai-com-verifiers-api-openapi.yml
  format: yaml
  label: Fleet Verifiers API
  slug: fleetai-com-verifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetai-com/openapi/fleetai-com-verifiers-api-openapi.yml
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
  domain: fleetai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 02:54:16 2027 GMT
  host: fleetai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 08:12:20 2027 GMT
  host: orchestrator.fleetai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fleet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fleet
provider_slug: fleetai-com
slug: fleetai-com-domain-security
source_filename: fleetai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fleetai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:54:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: orchestrator.fleetai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  3 08:12:20 2027 GMT\n  hsts: null\ndomains:\n- domain: fleetai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetai-com/security/fleetai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Reinforcement Learning Environments
- Evaluation
- Simulation
- Training Data
---
