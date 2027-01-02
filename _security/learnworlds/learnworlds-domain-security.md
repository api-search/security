---
api_specs:
- filename: learnworlds-courses-api-openapi.yml
  format: yaml
  label: LearnWorlds Courses API
  slug: learnworlds-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-courses-api-openapi.yml
- filename: learnworlds-enrollments-api-openapi.yml
  format: yaml
  label: LearnWorlds Enrollments API
  slug: learnworlds-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-enrollments-api-openapi.yml
- filename: learnworlds-payments-api-openapi.yml
  format: yaml
  label: LearnWorlds Payments API
  slug: learnworlds-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-payments-api-openapi.yml
- filename: learnworlds-progress-api-openapi.yml
  format: yaml
  label: LearnWorlds Progress API
  slug: learnworlds-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-progress-api-openapi.yml
- filename: learnworlds-tags-api-openapi.yml
  format: yaml
  label: LearnWorlds Tags API
  slug: learnworlds-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-tags-api-openapi.yml
- filename: learnworlds-users-api-openapi.yml
  format: yaml
  label: LearnWorlds Users API
  slug: learnworlds-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-users-api-openapi.yml
- filename: learnworlds-webhooks-api-openapi.yml
  format: yaml
  label: LearnWorlds Webhooks API
  slug: learnworlds-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/learnworlds/openapi/learnworlds-webhooks-api-openapi.yml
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
  domain: learnworlds.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: learnworlds.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:09:06 2027 GMT
  host: www.learnworlds.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 01:38:04 2027 GMT
  host: www.learnworlds.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LearnWorlds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LearnWorlds, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LearnWorlds
provider_slug: learnworlds
slug: learnworlds-domain-security
source_filename: learnworlds-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.learnworlds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:09:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.learnworlds.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:38:04 2027 GMT\n  hsts: null\ndomains:\n- domain: learnworlds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: learnworlds.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/learnworlds/security/learnworlds-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Online Courses
- LMS
- E-Learning
- Education
- Course Platform
- Creator Economy
---
