---
api_specs:
- filename: streak-boxes-api-openapi.yml
  format: yaml
  label: Streak Boxes API
  slug: streak-boxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-boxes-api-openapi.yml
- filename: streak-fields-api-openapi.yml
  format: yaml
  label: Streak Fields API
  slug: streak-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-fields-api-openapi.yml
- filename: streak-pipelines-api-openapi.yml
  format: yaml
  label: Streak Pipelines API
  slug: streak-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-pipelines-api-openapi.yml
- filename: streak-stages-api-openapi.yml
  format: yaml
  label: Streak Stages API
  slug: streak-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-stages-api-openapi.yml
- filename: streak-users-api-openapi.yml
  format: yaml
  label: Streak Users API
  slug: streak-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-users-api-openapi.yml
- filename: streak-webhooks-api-openapi.yml
  format: yaml
  label: Streak Webhooks API
  slug: streak-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-webhooks-api-openapi.yml
- filename: streak-news-feed-api-openapi.yml
  format: yaml
  label: Streak News Feed API
  slug: streak-news-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streak/openapi/streak-news-feed-api-openapi.yml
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
  domain: streak.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  1 23:25:43 2027 GMT
  host: www.streak.com
  hsts: false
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: streak.readme.io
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
- cert_expires: Feb 17 11:58:02 2027 GMT
  host: api.streak.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Streak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Streak, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Streak
provider_slug: streak
slug: streak-domain-security
source_filename: streak-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.streak.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:25:43 2027 GMT\n  hsts: false\n- host: streak.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.streak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: streak.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streak/security/streak-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Gmail
- Pipeline Management
- Email Tracking
- Productivity
- Small Business
- Workflows
---
