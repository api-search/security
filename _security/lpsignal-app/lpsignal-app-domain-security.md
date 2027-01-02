---
api_specs:
- filename: lpsignal-app-account-api-openapi.yml
  format: yaml
  label: LPSignal Account API
  slug: lpsignal-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-account-api-openapi.yml
- filename: lpsignal-app-agents-api-openapi.yml
  format: yaml
  label: LPSignal Agents API
  slug: lpsignal-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-agents-api-openapi.yml
- filename: lpsignal-app-meta-api-openapi.yml
  format: yaml
  label: LPSignal Meta API
  slug: lpsignal-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-meta-api-openapi.yml
- filename: lpsignal-app-pools-api-openapi.yml
  format: yaml
  label: LPSignal Pools API
  slug: lpsignal-app-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-pools-api-openapi.yml
- filename: lpsignal-app-signals-api-openapi.yml
  format: yaml
  label: LPSignal Signals API
  slug: lpsignal-app-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-signals-api-openapi.yml
- filename: lpsignal-app-smart-lps-api-openapi.yml
  format: yaml
  label: LPSignal smart LPs API
  slug: lpsignal-app-smart-lps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lpsignal-app/openapi/lpsignal-app-smart-lps-api-openapi.yml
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
  domain: lpsignal.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: lpsignal.app
  https: false
  https_record:
    present: false
- host: api.lpsignal.app
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LPSignal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LPSignal, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LPSignal
provider_slug: lpsignal-app
slug: lpsignal-app-domain-security
source_filename: lpsignal-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lpsignal.app\n  https_record:\n    present: false\n  https: false\n- host: api.lpsignal.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: lpsignal.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lpsignal-app/security/lpsignal-app-domain-security.yml
summary_line: DMARC
tags:
- LP Signals
- Impermanent Loss
---
