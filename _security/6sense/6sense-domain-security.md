---
api_specs:
- filename: 6sense-company-api-openapi.yml
  format: yaml
  label: 6sense Company API
  slug: 6sense-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/6sense/openapi/6sense-company-api-openapi.yml
- filename: 6sense-enrichment-api-openapi.yml
  format: yaml
  label: 6sense Enrichment API
  slug: 6sense-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/6sense/openapi/6sense-enrichment-api-openapi.yml
- filename: 6sense-people-api-openapi.yml
  format: yaml
  label: 6sense People API
  slug: 6sense-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/6sense/openapi/6sense-people-api-openapi.yml
- filename: 6sense-scoring-api-openapi.yml
  format: yaml
  label: 6sense Scoring API
  slug: 6sense-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/6sense/openapi/6sense-scoring-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 6sense.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: Jan 28 02:14:14 2027 GMT
  host: 6sense.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.6sense.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: epsilon.6sense.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 6sense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 6sense, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: 6sense
provider_slug: 6sense
slug: 6sense-domain-security
source_filename: 6sense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 6sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:14:14 2027 GMT\n  hsts: null\n- host: api.6sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: epsilon.6sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 6sense.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n \
  \ - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/6sense/security/6sense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Account Based Marketing
- Intent Data
- B2B
- Predictive Analytics
- Revenue
- Sales Intelligence
- Artificial Intelligence
- Marketing Technology
---
