---
api_specs:
- filename: rawquotes-io-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Insights API
  slug: rawquotes-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-insights-api-openapi.yml
- filename: rawquotes-io-plan-api-openapi.yml
  format: yaml
  label: RawQuotes Plan API
  slug: rawquotes-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-plan-api-openapi.yml
- filename: rawquotes-io-projects-api-openapi.yml
  format: yaml
  label: RawQuotes Projects API
  slug: rawquotes-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-projects-api-openapi.yml
- filename: rawquotes-io-responses-api-openapi.yml
  format: yaml
  label: RawQuotes Responses API
  slug: rawquotes-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-responses-api-openapi.yml
- filename: rawquotes-io-sources-api-openapi.yml
  format: yaml
  label: RawQuotes Sources API
  slug: rawquotes-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-sources-api-openapi.yml
- filename: rawquotes-io-surveys-api-openapi.yml
  format: yaml
  label: RawQuotes Surveys API
  slug: rawquotes-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-surveys-api-openapi.yml
- filename: rawquotes-io-tracked-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Tracked Insights API
  slug: rawquotes-io-tracked-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-tracked-insights-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rawquotes.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: rawquotes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RawQuotes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RawQuotes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: RawQuotes
provider_slug: rawquotes-io
slug: rawquotes-io-domain-security
source_filename: rawquotes-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rawquotes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rawquotes.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rawquotes-io/security/rawquotes-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Feedback
- SaaS
- Analytics
- CustomerInsights
---
