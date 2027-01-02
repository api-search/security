---
api_specs:
- filename: sumble-contact-lists-api-openapi.yml
  format: yaml
  label: Sumble Contact Lists API
  slug: sumble-contact-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-contact-lists-api-openapi.yml
- filename: sumble-jobs-api-openapi.yml
  format: yaml
  label: Sumble Jobs API
  slug: sumble-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-jobs-api-openapi.yml
- filename: sumble-organization-lists-api-openapi.yml
  format: yaml
  label: Sumble Organization Lists API
  slug: sumble-organization-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-organization-lists-api-openapi.yml
- filename: sumble-organizations-api-openapi.yml
  format: yaml
  label: Sumble Organizations API
  slug: sumble-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-organizations-api-openapi.yml
- filename: sumble-people-api-openapi.yml
  format: yaml
  label: Sumble People API
  slug: sumble-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-people-api-openapi.yml
- filename: sumble-projects-api-openapi.yml
  format: yaml
  label: Sumble Projects API
  slug: sumble-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-projects-api-openapi.yml
- filename: sumble-signals-api-openapi.yml
  format: yaml
  label: Sumble Signals API
  slug: sumble-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-signals-api-openapi.yml
- filename: sumble-support-api-openapi.yml
  format: yaml
  label: Sumble Support API
  slug: sumble-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-support-api-openapi.yml
- filename: sumble-teams-api-openapi.yml
  format: yaml
  label: Sumble Teams API
  slug: sumble-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-teams-api-openapi.yml
- filename: sumble-technologies-api-openapi.yml
  format: yaml
  label: Sumble Technologies API
  slug: sumble-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumble/openapi/sumble-technologies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sumble.com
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
  - hubspot
hosts:
- cert_expires: Feb 27 15:18:34 2027 GMT
  host: sumble.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 14:57:52 2027 GMT
  host: docs.sumble.com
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
- cert_expires: Feb 10 06:13:42 2027 GMT
  host: api.sumble.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sumble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sumble, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sumble
provider_slug: sumble
slug: sumble-domain-security
source_filename: sumble-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sumble.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:18:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sumble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 14:57:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sumble.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:13:42 2027 GMT\n  hsts: null\ndomains:\n- domain: sumble.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sumble/security/sumble-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Account Intelligence
- Sales Intelligence
- Data Enrichment
- Go-To-Market
- Technographics
- People Data
- Job Posts
- Signals
- MCP
---
