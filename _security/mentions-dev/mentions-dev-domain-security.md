---
api_specs:
- filename: mentions-dev-account-api-openapi.yml
  format: yaml
  label: Mentions.dev Account API
  slug: mentions-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-account-api-openapi.yml
- filename: mentions-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Mentions.dev Agent sign-up API
  slug: mentions-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-agent-sign-up-api-openapi.yml
- filename: mentions-dev-analytics-api-openapi.yml
  format: yaml
  label: Mentions.dev Analytics API
  slug: mentions-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-analytics-api-openapi.yml
- filename: mentions-dev-answers-api-openapi.yml
  format: yaml
  label: Mentions.dev Answers API
  slug: mentions-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-answers-api-openapi.yml
- filename: mentions-dev-brands-api-openapi.yml
  format: yaml
  label: Mentions.dev Brands API
  slug: mentions-dev-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-brands-api-openapi.yml
- filename: mentions-dev-events-api-openapi.yml
  format: yaml
  label: Mentions.dev Events API
  slug: mentions-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-events-api-openapi.yml
- filename: mentions-dev-mentions-api-openapi.yml
  format: yaml
  label: Mentions.dev Mentions API
  slug: mentions-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-mentions-api-openapi.yml
- filename: mentions-dev-monitors-api-openapi.yml
  format: yaml
  label: Mentions.dev Monitors API
  slug: mentions-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-monitors-api-openapi.yml
- filename: mentions-dev-reviews-api-openapi.yml
  format: yaml
  label: Mentions.dev Reviews API
  slug: mentions-dev-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-reviews-api-openapi.yml
- filename: mentions-dev-rules-api-openapi.yml
  format: yaml
  label: Mentions.dev Rules API
  slug: mentions-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-rules-api-openapi.yml
- filename: mentions-dev-search-api-openapi.yml
  format: yaml
  label: Mentions.dev Search API
  slug: mentions-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-search-api-openapi.yml
- filename: mentions-dev-social-api-openapi.yml
  format: yaml
  label: Mentions.dev Social API
  slug: mentions-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-social-api-openapi.yml
- filename: mentions-dev-views-api-openapi.yml
  format: yaml
  label: Mentions.dev Views API
  slug: mentions-dev-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-views-api-openapi.yml
- filename: mentions-dev-webhooks-api-openapi.yml
  format: yaml
  label: Mentions.dev Webhooks API
  slug: mentions-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mentions.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 13:32:21 2027 GMT
  host: mentions.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mentions.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mentions.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mentions.dev
provider_slug: mentions-dev
slug: mentions-dev-domain-security
source_filename: mentions-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mentions.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:32:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mentions.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mentions-dev/security/mentions-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brand Monitoring
- AI Visibility
- Answer Engine Optimization
- Social Listening
- Reviews
- Search
- MCP
- AI Agents
---
