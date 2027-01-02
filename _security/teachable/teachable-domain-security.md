---
api_specs:
- filename: teachable-courses-api-openapi.yml
  format: yaml
  label: Teachable Courses API
  slug: teachable-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-courses-api-openapi.yml
- filename: teachable-enrollments-api-openapi.yml
  format: yaml
  label: Teachable Enrollments API
  slug: teachable-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-enrollments-api-openapi.yml
- filename: teachable-lectures-api-openapi.yml
  format: yaml
  label: Teachable Lectures API
  slug: teachable-lectures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-lectures-api-openapi.yml
- filename: teachable-quizzes-api-openapi.yml
  format: yaml
  label: Teachable Quizzes API
  slug: teachable-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-quizzes-api-openapi.yml
- filename: teachable-transactions-api-openapi.yml
  format: yaml
  label: Teachable Transactions API
  slug: teachable-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-transactions-api-openapi.yml
- filename: teachable-users-api-openapi.yml
  format: yaml
  label: Teachable Users API
  slug: teachable-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-users-api-openapi.yml
- filename: teachable-videos-api-openapi.yml
  format: yaml
  label: Teachable Videos API
  slug: teachable-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-videos-api-openapi.yml
- filename: teachable-webhooks-api-openapi.yml
  format: yaml
  label: Teachable Webhooks API
  slug: teachable-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-webhooks-api-openapi.yml
- filename: teachable-current-user-api-openapi.yml
  format: yaml
  label: Teachable Current User API
  slug: teachable-current-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-current-user-api-openapi.yml
- filename: teachable-pricing-plans-api-openapi.yml
  format: yaml
  label: Teachable Pricing Plans API
  slug: teachable-pricing-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachable/openapi/teachable-pricing-plans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: teachable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - stripe
  - zoom
hosts:
- cert_expires: Feb 21 20:49:52 2027 GMT
  host: teachable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 12:43:23 2027 GMT
  host: docs.teachable.com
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
- cert_expires: Mar  5 21:59:50 2027 GMT
  host: developers.teachable.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teachable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teachable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Teachable
provider_slug: teachable
slug: teachable-domain-security
source_filename: teachable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teachable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 20:49:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.teachable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:43:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.teachable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:59:50 2027 GMT\n  hsts: null\ndomains:\n- domain: teachable.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teachable/security/teachable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Online Courses
- E-Learning
- Education
- Course Management
- Enrollment
- Coaching
- Membership
- Transaction
- Creator Economy
---
