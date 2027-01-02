---
api_specs:
- filename: powerreviews-b2b-answer-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Answer API
  slug: powerreviews-b2b-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-answer-api-openapi.yml
- filename: powerreviews-b2b-merchantresponse-api-openapi.yml
  format: yaml
  label: PowerReviews B2B MerchantResponse API
  slug: powerreviews-b2b-merchantresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-merchantresponse-api-openapi.yml
- filename: powerreviews-b2b-question-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Question API
  slug: powerreviews-b2b-question-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-question-api-openapi.yml
- filename: powerreviews-b2b-write-a-review-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Write a Review API
  slug: powerreviews-b2b-write-a-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-write-a-review-api-openapi.yml
- filename: powerreviews-configuration-api-openapi.yml
  format: yaml
  label: PowerReviews Configuration API
  slug: powerreviews-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-configuration-api-openapi.yml
- filename: powerreviews-q-a-api-openapi.yml
  format: yaml
  label: PowerReviews Q&A API
  slug: powerreviews-q-a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-q-a-api-openapi.yml
- filename: powerreviews-reviews-api-openapi.yml
  format: yaml
  label: PowerReviews Reviews API
  slug: powerreviews-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-reviews-api-openapi.yml
- filename: powerreviews-snippets-api-openapi.yml
  format: yaml
  label: PowerReviews Snippets API
  slug: powerreviews-snippets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-snippets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: powerreviews.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 22 16:17:39 2027 GMT
  host: www.powerreviews.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: developers.powerreviews.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: writeservices.powerreviews.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PowerReviews Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PowerReviews, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PowerReviews
provider_slug: powerreviews
slug: powerreviews-domain-security
source_filename: powerreviews-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.powerreviews.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:17:39 2027 GMT\n  hsts: false\n- host: developers.powerreviews.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\n- host: writeservices.powerreviews.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: powerreviews.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/powerreviews/security/powerreviews-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- Ratings and Reviews
- User Generated Content
- Retail
- Marketing
- Syndication
- Questions and Answers
- Product Data
---
