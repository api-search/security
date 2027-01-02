---
api_specs:
- filename: evrim-answers-api-openapi.yml
  format: yaml
  label: Evrim Answers API
  slug: evrim-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-answers-api-openapi.yml
- filename: evrim-blank-api-openapi.yml
  format: yaml
  label: Evrim Blank API
  slug: evrim-blank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-blank-api-openapi.yml
- filename: evrim-bulk-api-openapi.yml
  format: yaml
  label: Evrim Bulk API
  slug: evrim-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-bulk-api-openapi.yml
- filename: evrim-collections-api-openapi.yml
  format: yaml
  label: Evrim Collections API
  slug: evrim-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-collections-api-openapi.yml
- filename: evrim-compose-api-openapi.yml
  format: yaml
  label: Evrim Compose API
  slug: evrim-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-compose-api-openapi.yml
- filename: evrim-costs-api-openapi.yml
  format: yaml
  label: Evrim Costs API
  slug: evrim-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-costs-api-openapi.yml
- filename: evrim-created-fields-api-openapi.yml
  format: yaml
  label: Evrim Created Fields API
  slug: evrim-created-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-created-fields-api-openapi.yml
- filename: evrim-extract-api-openapi.yml
  format: yaml
  label: Evrim Extract API
  slug: evrim-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-extract-api-openapi.yml
- filename: evrim-fields-api-openapi.yml
  format: yaml
  label: Evrim Fields API
  slug: evrim-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-fields-api-openapi.yml
- filename: evrim-health-api-openapi.yml
  format: yaml
  label: Evrim Health API
  slug: evrim-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-health-api-openapi.yml
- filename: evrim-prod-api-openapi.yml
  format: yaml
  label: Evrim Prod API
  slug: evrim-prod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-prod-api-openapi.yml
- filename: evrim-profiles-api-openapi.yml
  format: yaml
  label: Evrim Profiles API
  slug: evrim-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-profiles-api-openapi.yml
- filename: evrim-prompt-templates-api-openapi.yml
  format: yaml
  label: Evrim Prompt Templates API
  slug: evrim-prompt-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-prompt-templates-api-openapi.yml
- filename: evrim-questions-api-openapi.yml
  format: yaml
  label: Evrim Questions API
  slug: evrim-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-questions-api-openapi.yml
- filename: evrim-snapshots-api-openapi.yml
  format: yaml
  label: Evrim Snapshots API
  slug: evrim-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-snapshots-api-openapi.yml
- filename: evrim-tags-api-openapi.yml
  format: yaml
  label: Evrim Tags API
  slug: evrim-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-tags-api-openapi.yml
- filename: evrim-templates-api-openapi.yml
  format: yaml
  label: Evrim Templates API
  slug: evrim-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-templates-api-openapi.yml
- filename: evrim-transform-api-openapi.yml
  format: yaml
  label: Evrim Transform API
  slug: evrim-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evrim/openapi/evrim-transform-api-openapi.yml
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
  domain: evrim.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 00:51:44 2027 GMT
  host: www.evrim.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.evrim.ai
  https: false
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: api.evrim.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Evrim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evrim, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Evrim
provider_slug: evrim
slug: evrim-domain-security
source_filename: evrim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evrim.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:51:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.evrim.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: false\n- host: api.evrim.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: evrim.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evrim/security/evrim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Intelligence
- Signals
- Data Enrichment
- Profiles
- Entity Resolution
- Defense
- Financial Services
- Government
---
