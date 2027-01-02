---
api_specs:
- filename: zairalabs-ai-account-api-openapi.yml
  format: yaml
  label: Zaira Labs Account API
  slug: zairalabs-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-account-api-openapi.yml
- filename: zairalabs-ai-bug-report-api-openapi.yml
  format: yaml
  label: Zaira Labs Bug Report API
  slug: zairalabs-ai-bug-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-bug-report-api-openapi.yml
- filename: zairalabs-ai-catalog-api-openapi.yml
  format: yaml
  label: Zaira Labs Catalog API
  slug: zairalabs-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-catalog-api-openapi.yml
- filename: zairalabs-ai-categories-api-openapi.yml
  format: yaml
  label: Zaira Labs Categories API
  slug: zairalabs-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-categories-api-openapi.yml
- filename: zairalabs-ai-compare-api-openapi.yml
  format: yaml
  label: Zaira Labs Compare API
  slug: zairalabs-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-compare-api-openapi.yml
- filename: zairalabs-ai-health-api-openapi.yml
  format: yaml
  label: Zaira Labs Health API
  slug: zairalabs-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-health-api-openapi.yml
- filename: zairalabs-ai-report-api-openapi.yml
  format: yaml
  label: Zaira Labs Report API
  slug: zairalabs-ai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-report-api-openapi.yml
- filename: zairalabs-ai-request-tool-api-openapi.yml
  format: yaml
  label: Zaira Labs Request Tool API
  slug: zairalabs-ai-request-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-request-tool-api-openapi.yml
- filename: zairalabs-ai-scopes-api-openapi.yml
  format: yaml
  label: Zaira Labs Scopes API
  slug: zairalabs-ai-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-scopes-api-openapi.yml
- filename: zairalabs-ai-search-api-openapi.yml
  format: yaml
  label: Zaira Labs Search API
  slug: zairalabs-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-search-api-openapi.yml
- filename: zairalabs-ai-stacks-api-openapi.yml
  format: yaml
  label: Zaira Labs Stacks API
  slug: zairalabs-ai-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-stacks-api-openapi.yml
- filename: zairalabs-ai-tools-api-openapi.yml
  format: yaml
  label: Zaira Labs Tools API
  slug: zairalabs-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-tools-api-openapi.yml
- filename: zairalabs-ai-typeahead-api-openapi.yml
  format: yaml
  label: Zaira Labs Typeahead API
  slug: zairalabs-ai-typeahead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-typeahead-api-openapi.yml
- filename: zairalabs-ai-versions-api-openapi.yml
  format: yaml
  label: Zaira Labs Versions API
  slug: zairalabs-ai-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zairalabs-ai/openapi/zairalabs-ai-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: zairalabs.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: zairalabs.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 03:49:11 2027 GMT
  host: zairalabs.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  6 03:49:11 2027 GMT
  host: app.zairalabs.ai
  hsts: false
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
name: Zaira Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaira Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Zaira Labs
provider_slug: zairalabs-ai
slug: zairalabs-ai-domain-security
source_filename: zairalabs-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zairalabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 03:49:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.zairalabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 03:49:11 2027 GMT\n  hsts: false\ndomains:\n- domain: zairalabs.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: zairalabs.ai\n      alpn:\n      - h2\n    agents:\
  \ []\n"
source_yaml_url: https://artifacts.apis.io/zairalabs-ai/security/zairalabs-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Agents
- Developer Tools
- guide
---
