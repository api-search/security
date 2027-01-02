---
api_specs:
- filename: xoxoday-gift-cards-api-openapi.yml
  format: yaml
  label: Xoxoday Gift Cards API
  slug: xoxoday-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xoxoday/openapi/xoxoday-gift-cards-api-openapi.yml
- filename: xoxoday-authentication-api-openapi.yml
  format: yaml
  label: Xoxoday Authentication API
  slug: xoxoday-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xoxoday/openapi/xoxoday-authentication-api-openapi.yml
- filename: xoxoday-reward-links-api-openapi.yml
  format: yaml
  label: Xoxoday Reward Links API
  slug: xoxoday-reward-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xoxoday/openapi/xoxoday-reward-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: xoxoday.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Mar 11 14:01:28 2027 GMT
  host: www.xoxoday.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 04:47:06 2027 GMT
  host: developers.xoxoday.com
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
- cert_expires: Feb 13 20:22:41 2027 GMT
  host: accounts.xoxoday.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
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
name: Xoxoday Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xoxoday, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Xoxoday
provider_slug: xoxoday
slug: xoxoday-domain-security
source_filename: xoxoday-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xoxoday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:01:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.xoxoday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:47:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: accounts.xoxoday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:22:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: xoxoday.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n \
  \ - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xoxoday/security/xoxoday-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rewards
- Employee Engagement
- Gift Cards
- Incentives
- Loyalty
- Recognition
- Digital Rewards
- Points Programs
- Redemptions
- Fintech
- Loyalty & Incentives
---
