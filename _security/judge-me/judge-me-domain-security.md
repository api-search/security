---
api_specs:
- filename: judge-me-products-api-openapi.yml
  format: yaml
  label: Judge.me Products API
  slug: judge-me-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-products-api-openapi.yml
- filename: judge-me-review-requests-api-openapi.yml
  format: yaml
  label: Judge.me Review Requests API
  slug: judge-me-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-review-requests-api-openapi.yml
- filename: judge-me-reviews-api-openapi.yml
  format: yaml
  label: Judge.me Reviews API
  slug: judge-me-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-reviews-api-openapi.yml
- filename: judge-me-widgets-api-openapi.yml
  format: yaml
  label: Judge.me Widgets API
  slug: judge-me-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-widgets-api-openapi.yml
- filename: judge-me-main-widgets-api-openapi.yml
  format: yaml
  label: Judge.me Main Widgets API
  slug: judge-me-main-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-main-widgets-api-openapi.yml
- filename: judge-me-other-widgets-api-openapi.yml
  format: yaml
  label: Judge.me Other Widgets API
  slug: judge-me-other-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-other-widgets-api-openapi.yml
- filename: judge-me-private-replies-api-openapi.yml
  format: yaml
  label: Judge.me Private Replies API
  slug: judge-me-private-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-private-replies-api-openapi.yml
- filename: judge-me-replies-api-openapi.yml
  format: yaml
  label: Judge.me Replies API
  slug: judge-me-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-replies-api-openapi.yml
- filename: judge-me-reviewers-api-openapi.yml
  format: yaml
  label: Judge.me Reviewers API
  slug: judge-me-reviewers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-reviewers-api-openapi.yml
- filename: judge-me-settings-api-openapi.yml
  format: yaml
  label: Judge.me Settings API
  slug: judge-me-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-settings-api-openapi.yml
- filename: judge-me-shops-api-openapi.yml
  format: yaml
  label: Judge.me Shops API
  slug: judge-me-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-shops-api-openapi.yml
- filename: judge-me-webhooks-api-openapi.yml
  format: yaml
  label: Judge.me Webhooks API
  slug: judge-me-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/judge-me/openapi/judge-me-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: judge.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: judge.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.judge.me
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Judge.me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Judge.me, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Judge.me
provider_slug: judge-me
slug: judge-me-domain-security
source_filename: judge-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: judge.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.judge.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: judge.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/judge-me/security/judge-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reviews
- E-Commerce
- Shopify
- Ratings
- Social Proof
---
