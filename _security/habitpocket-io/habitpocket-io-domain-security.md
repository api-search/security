---
api_specs:
- filename: habitpocket-io-publicaccount-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Account API
  slug: habitpocket-io-publicaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicaccount-api-openapi.yml
- filename: habitpocket-io-publiccharts-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Charts API
  slug: habitpocket-io-publiccharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiccharts-api-openapi.yml
- filename: habitpocket-io-publicentries-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Entries API
  slug: habitpocket-io-publicentries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicentries-api-openapi.yml
- filename: habitpocket-io-publichabits-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Habits API
  slug: habitpocket-io-publichabits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publichabits-api-openapi.yml
- filename: habitpocket-io-publiclayout-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Layout API
  slug: habitpocket-io-publiclayout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publiclayout-api-openapi.yml
- filename: habitpocket-io-publicsections-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Sections API
  slug: habitpocket-io-publicsections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicsections-api-openapi.yml
- filename: habitpocket-io-publicstats-api-openapi.yml
  format: yaml
  label: Habit Pocket Public Stats API
  slug: habitpocket-io-publicstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/habitpocket-io/openapi/habitpocket-io-publicstats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: habitpocket.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 20:14:39 2027 GMT
  host: habitpocket.io
  hsts: false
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
name: Habit Pocket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Habit Pocket, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Habit Pocket
provider_slug: habitpocket-io
slug: habitpocket-io-domain-security
source_filename: habitpocket-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: habitpocket.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:14:39 2027 GMT\n  hsts: false\ndomains:\n- domain: habitpocket.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/habitpocket-io/security/habitpocket-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Habit Tracking
- Personal Productivity
- Health and Wellness
- Quantified Self
- MCP
- REST API
---
