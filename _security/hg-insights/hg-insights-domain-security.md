---
api_specs:
- filename: hg-insights-catalog-api-openapi.yml
  format: yaml
  label: HG Insights Catalog API
  slug: hg-insights-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-catalog-api-openapi.yml
- filename: hg-insights-companies-api-openapi.yml
  format: yaml
  label: HG Insights Companies API
  slug: hg-insights-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-companies-api-openapi.yml
- filename: hg-insights-contacts-api-openapi.yml
  format: yaml
  label: HG Insights Contacts API
  slug: hg-insights-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contacts-api-openapi.yml
- filename: hg-insights-contracts-api-openapi.yml
  format: yaml
  label: HG Insights Contracts API
  slug: hg-insights-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contracts-api-openapi.yml
- filename: hg-insights-credits-api-openapi.yml
  format: yaml
  label: HG Insights Credits API
  slug: hg-insights-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-credits-api-openapi.yml
- filename: hg-insights-industries-api-openapi.yml
  format: yaml
  label: HG Insights Industries API
  slug: hg-insights-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-industries-api-openapi.yml
- filename: hg-insights-intent-api-openapi.yml
  format: yaml
  label: HG Insights Intent API
  slug: hg-insights-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-intent-api-openapi.yml
- filename: hg-insights-mentions-api-openapi.yml
  format: yaml
  label: HG Insights Mentions API
  slug: hg-insights-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-mentions-api-openapi.yml
- filename: hg-insights-products-api-openapi.yml
  format: yaml
  label: HG Insights Products API
  slug: hg-insights-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-products-api-openapi.yml
- filename: hg-insights-scoring-api-openapi.yml
  format: yaml
  label: HG Insights Scoring API
  slug: hg-insights-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-scoring-api-openapi.yml
- filename: hg-insights-time-series-api-openapi.yml
  format: yaml
  label: HG Insights Time Series API
  slug: hg-insights-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-time-series-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hginsights.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - openai
  - twilio
hosts:
- cert_expires: Mar  7 11:27:17 2027 GMT
  host: hginsights.com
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
- cert_expires: Mar  7 23:59:59 2027 GMT
  host: api.hginsights.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HG Insights Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HG Insights, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HG Insights
provider_slug: hg-insights
slug: hg-insights-domain-security
source_filename: hg-insights-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hginsights.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:27:17 2027 GMT\n  hsts: false\n- host: api.hginsights.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hginsights.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hg-insights/security/hg-insights-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- B2B
- Data
- Intelligence
- Marketing
---
