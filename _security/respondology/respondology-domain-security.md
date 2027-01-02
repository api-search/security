---
api_specs:
- filename: respondology-comment-results-api-openapi.yml
  format: yaml
  label: Respondology Comment Results API
  slug: respondology-comment-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-comment-results-api-openapi.yml
- filename: respondology-comments-api-openapi.yml
  format: yaml
  label: Respondology Comments API
  slug: respondology-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-comments-api-openapi.yml
- filename: respondology-moderation-reasons-api-openapi.yml
  format: yaml
  label: Respondology Moderation Reasons API
  slug: respondology-moderation-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-moderation-reasons-api-openapi.yml
- filename: respondology-post-results-api-openapi.yml
  format: yaml
  label: Respondology Post Results API
  slug: respondology-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-post-results-api-openapi.yml
- filename: respondology-posts-api-openapi.yml
  format: yaml
  label: Respondology Posts API
  slug: respondology-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-posts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: respondology.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: respondology.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:23:37 2027 GMT
  host: respondology.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: webhooks.respondology.io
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
name: Respondology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Respondology, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Respondology
provider_slug: respondology
slug: respondology-domain-security
source_filename: respondology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: respondology.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:23:37 2027 GMT\n  hsts: false\n- host: webhooks.respondology.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: respondology.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: respondology.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/respondology/security/respondology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Content Moderation
- Social Media
- Comment Moderation
- Trust and Safety
- Artificial Intelligence
- Brand Protection
- Social Listening
- Webhook
- Marketing
---
