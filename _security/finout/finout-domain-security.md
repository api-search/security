---
api_specs:
- filename: finout-cost-api-openapi.yml
  format: yaml
  label: Finout Cost API
  slug: finout-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-cost-api-openapi.yml
- filename: finout-costguard-api-openapi.yml
  format: yaml
  label: Finout CostGuard API
  slug: finout-costguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-costguard-api-openapi.yml
- filename: finout-endpoints-api-openapi.yml
  format: yaml
  label: Finout Endpoints API
  slug: finout-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-endpoints-api-openapi.yml
- filename: finout-query-language-api-openapi.yml
  format: yaml
  label: Finout Query Language API
  slug: finout-query-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-query-language-api-openapi.yml
- filename: finout-virtual-tag-metadata-api-openapi.yml
  format: yaml
  label: Finout Virtual Tag Metadata API
  slug: finout-virtual-tag-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-virtual-tag-metadata-api-openapi.yml
- filename: finout-virtual-tags-api-openapi.yml
  format: yaml
  label: Finout Virtual Tags API
  slug: finout-virtual-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finout/openapi/finout-virtual-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finout.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 18 19:00:45 2027 GMT
  host: www.finout.io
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
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: app.finout.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Finout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finout, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Finout
provider_slug: finout
slug: finout-domain-security
source_filename: finout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finout.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:00:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.finout.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: finout.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finout/security/finout-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Budgets
- Costs
- FinOps
---
