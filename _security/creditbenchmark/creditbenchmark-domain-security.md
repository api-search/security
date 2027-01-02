---
api_specs:
- filename: creditbenchmark-analytics-api-openapi.yml
  format: yaml
  label: Credit Benchmark Analytics API
  slug: creditbenchmark-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-analytics-api-openapi.yml
- filename: creditbenchmark-authentication-api-openapi.yml
  format: yaml
  label: Credit Benchmark Authentication API
  slug: creditbenchmark-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-authentication-api-openapi.yml
- filename: creditbenchmark-contributor-data-api-openapi.yml
  format: yaml
  label: Credit Benchmark Contributor Data API
  slug: creditbenchmark-contributor-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-contributor-data-api-openapi.yml
- filename: creditbenchmark-entity-data-api-openapi.yml
  format: yaml
  label: Credit Benchmark Entity Data API
  slug: creditbenchmark-entity-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-entity-data-api-openapi.yml
- filename: creditbenchmark-entity-matching-api-openapi.yml
  format: yaml
  label: Credit Benchmark Entity Matching API
  slug: creditbenchmark-entity-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-entity-matching-api-openapi.yml
- filename: creditbenchmark-portfolio-analytics-api-openapi.yml
  format: yaml
  label: Credit Benchmark Portfolio Analytics API
  slug: creditbenchmark-portfolio-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-portfolio-analytics-api-openapi.yml
- filename: creditbenchmark-data-api-openapi.yml
  format: yaml
  label: Credit Benchmark Data API
  slug: creditbenchmark-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-data-api-openapi.yml
- filename: creditbenchmark-entity-resolution-api-openapi.yml
  format: yaml
  label: Credit Benchmark Entity Resolution API
  slug: creditbenchmark-entity-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-entity-resolution-api-openapi.yml
- filename: creditbenchmark-metadata-api-openapi.yml
  format: yaml
  label: Credit Benchmark Metadata API
  slug: creditbenchmark-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creditbenchmark/openapi/creditbenchmark-metadata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "starfieldtech.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creditbenchmark.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - openai
hosts:
- cert_expires: Jan 18 10:38:46 2027 GMT
  host: www.creditbenchmark.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 06:17:53 2027 GMT
  host: docs.creditbenchmark.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 10:38:46 2027 GMT
  host: gateway.creditbenchmark.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Credit Benchmark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credit Benchmark, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Credit Benchmark
provider_slug: creditbenchmark
slug: creditbenchmark-domain-security
source_filename: creditbenchmark-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creditbenchmark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:38:46 2027 GMT\n  hsts: false\n- host: docs.creditbenchmark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:17:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gateway.creditbenchmark.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:38:46 2027 GMT\n  hsts: null\ndomains:\n- domain: creditbenchmark.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"starfieldtech.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - cisco\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creditbenchmark/security/creditbenchmark-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Credit Risk
- Financial Data
- Credit Ratings
- Analytics
- Risk Management
- Entity Resolution
- Consensus Data
---
