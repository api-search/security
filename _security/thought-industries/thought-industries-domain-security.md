---
api_specs:
- filename: thought-industries-content-api-openapi.yml
  format: yaml
  label: Thought Industries Content API
  slug: thought-industries-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-content-api-openapi.yml
- filename: thought-industries-courses-api-openapi.yml
  format: yaml
  label: Thought Industries Courses API
  slug: thought-industries-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-courses-api-openapi.yml
- filename: thought-industries-enrollments-api-openapi.yml
  format: yaml
  label: Thought Industries Enrollments API
  slug: thought-industries-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-enrollments-api-openapi.yml
- filename: thought-industries-groups-api-openapi.yml
  format: yaml
  label: Thought Industries Groups API
  slug: thought-industries-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-groups-api-openapi.yml
- filename: thought-industries-reports-api-openapi.yml
  format: yaml
  label: Thought Industries Reports API
  slug: thought-industries-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-reports-api-openapi.yml
- filename: thought-industries-users-api-openapi.yml
  format: yaml
  label: Thought Industries Users API
  slug: thought-industries-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thought-industries/openapi/thought-industries-users-api-openapi.yml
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
  domain: thoughtindustries.com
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
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 18 02:14:54 2027 GMT
  host: www.thoughtindustries.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 00:16:12 2027 GMT
  host: developer.thoughtindustries.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Thought Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thought Industries, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Thought Industries
provider_slug: thought-industries
slug: thought-industries-domain-security
source_filename: thought-industries-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thoughtindustries.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:14:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.thoughtindustries.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:16:12 2027 GMT\n  hsts: false\ndomains:\n- domain: thoughtindustries.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/thought-industries/security/thought-industries-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Learning
- LMS
- LXP
- E-Learning
- Training
---
