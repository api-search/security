---
api_specs:
- filename: fincatch-io-account-api-openapi.yml
  format: yaml
  label: FinCatch Account API
  slug: fincatch-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-account-api-openapi.yml
- filename: fincatch-io-companies-api-openapi.yml
  format: yaml
  label: FinCatch Companies API
  slug: fincatch-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-companies-api-openapi.yml
- filename: fincatch-io-corpus-api-openapi.yml
  format: yaml
  label: FinCatch Corpus API
  slug: fincatch-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-corpus-api-openapi.yml
- filename: fincatch-io-events-api-openapi.yml
  format: yaml
  label: FinCatch Events API
  slug: fincatch-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-events-api-openapi.yml
- filename: fincatch-io-graph-api-openapi.yml
  format: yaml
  label: FinCatch Graph API
  slug: fincatch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-graph-api-openapi.yml
- filename: fincatch-io-meta-api-openapi.yml
  format: yaml
  label: FinCatch Meta API
  slug: fincatch-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-meta-api-openapi.yml
- filename: fincatch-io-resolve-api-openapi.yml
  format: yaml
  label: FinCatch Resolve API
  slug: fincatch-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-resolve-api-openapi.yml
- filename: fincatch-io-scenarios-api-openapi.yml
  format: yaml
  label: FinCatch Scenarios API
  slug: fincatch-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-scenarios-api-openapi.yml
- filename: fincatch-io-search-api-openapi.yml
  format: yaml
  label: FinCatch Search API
  slug: fincatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-search-api-openapi.yml
- filename: fincatch-io-signals-api-openapi.yml
  format: yaml
  label: FinCatch Signals API
  slug: fincatch-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-signals-api-openapi.yml
- filename: fincatch-io-themes-api-openapi.yml
  format: yaml
  label: FinCatch Themes API
  slug: fincatch-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-themes-api-openapi.yml
- filename: fincatch-io-validation-api-openapi.yml
  format: yaml
  label: FinCatch Validation API
  slug: fincatch-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-validation-api-openapi.yml
- filename: fincatch-io-watchlist-api-openapi.yml
  format: yaml
  label: FinCatch Watchlist API
  slug: fincatch-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-watchlist-api-openapi.yml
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
  domain: fincatch.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 05:29:41 2027 GMT
  host: fincatch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FinCatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinCatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FinCatch
provider_slug: fincatch-io
slug: fincatch-io-domain-security
source_filename: fincatch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fincatch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:29:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fincatch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fincatch-io/security/fincatch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Data
- Investment Research
- Knowledge Graph
- Market Intelligence
- MCP
- SEC Filings
- AI Agents
---
