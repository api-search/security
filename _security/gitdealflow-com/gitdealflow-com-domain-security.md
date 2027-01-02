---
api_specs:
- filename: gitdealflow-com-agents-api-openapi.yml
  format: yaml
  label: GitDealFlow Agents API
  slug: gitdealflow-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-agents-api-openapi.yml
- filename: gitdealflow-com-answer-api-openapi.yml
  format: yaml
  label: GitDealFlow Answer API
  slug: gitdealflow-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-answer-api-openapi.yml
- filename: gitdealflow-com-badges-api-openapi.yml
  format: yaml
  label: GitDealFlow Badges API
  slug: gitdealflow-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-badges-api-openapi.yml
- filename: gitdealflow-com-brand-api-openapi.yml
  format: yaml
  label: GitDealFlow Brand API
  slug: gitdealflow-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-brand-api-openapi.yml
- filename: gitdealflow-com-business-model-api-openapi.yml
  format: yaml
  label: GitDealFlow Business Model API
  slug: gitdealflow-com-business-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-business-model-api-openapi.yml
- filename: gitdealflow-com-citation-api-openapi.yml
  format: yaml
  label: GitDealFlow Citation API
  slug: gitdealflow-com-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-citation-api-openapi.yml
- filename: gitdealflow-com-community-api-openapi.yml
  format: yaml
  label: GitDealFlow Community API
  slug: gitdealflow-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-community-api-openapi.yml
- filename: gitdealflow-com-deep-signal-api-openapi.yml
  format: yaml
  label: GitDealFlow Deep Signal API
  slug: gitdealflow-com-deep-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-deep-signal-api-openapi.yml
- filename: gitdealflow-com-glossary-api-openapi.yml
  format: yaml
  label: GitDealFlow Glossary API
  slug: gitdealflow-com-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-glossary-api-openapi.yml
- filename: gitdealflow-com-markets-api-openapi.yml
  format: yaml
  label: GitDealFlow Markets API
  slug: gitdealflow-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-markets-api-openapi.yml
- filename: gitdealflow-com-meta-api-openapi.yml
  format: yaml
  label: GitDealFlow Meta API
  slug: gitdealflow-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-meta-api-openapi.yml
- filename: gitdealflow-com-methodology-api-openapi.yml
  format: yaml
  label: GitDealFlow Methodology API
  slug: gitdealflow-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-methodology-api-openapi.yml
- filename: gitdealflow-com-scout-api-openapi.yml
  format: yaml
  label: GitDealFlow Scout API
  slug: gitdealflow-com-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-scout-api-openapi.yml
- filename: gitdealflow-com-search-api-openapi.yml
  format: yaml
  label: GitDealFlow Search API
  slug: gitdealflow-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-search-api-openapi.yml
- filename: gitdealflow-com-signals-api-openapi.yml
  format: yaml
  label: GitDealFlow Signals API
  slug: gitdealflow-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-signals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitdealflow.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 09:43:13 2027 GMT
  host: gitdealflow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:25:55 2027 GMT
  host: signals.gitdealflow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GitDealFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GitDealFlow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GitDealFlow
provider_slug: gitdealflow-com
slug: gitdealflow-com-domain-security
source_filename: gitdealflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gitdealflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: signals.gitdealflow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gitdealflow.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitdealflow-com/security/gitdealflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Venture Capital
- Deal Flow
- Startups
- GitHub
- Alternative Data
- Investing
- MCP
- Agents
- Developer Tools
- A2A
---
