---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: UserVoice Admin API
  slug: uservoice-admin-api
  spec_type: OpenAPI
  url: https://developer.uservoice.com/docs/api/v2/reference/
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uservoice.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 21:49:36 2027 GMT
  host: www.uservoice.com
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
- cert_expires: Feb  1 08:36:17 2027 GMT
  host: developer.uservoice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 18:06:45 2027 GMT
  host: subdomain.uservoice.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UserVoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UserVoice, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UserVoice
provider_slug: uservoice
slug: uservoice-domain-security
source_filename: uservoice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uservoice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:49:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.uservoice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 08:36:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: subdomain.uservoice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:06:45 2027 GMT\n  hsts: null\ndomains:\n- domain: uservoice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n\
  \  - microsoft\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uservoice/security/uservoice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Feedback
- Idea Management
- Customer Feedback
- Product Roadmap
- Voting
- Feature Requests
- User Research
- Software-as-a-Service
---
