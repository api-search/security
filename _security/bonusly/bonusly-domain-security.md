---
api_specs:
- filename: bonusly-analytics-api-openapi.yml
  format: yaml
  label: Bonusly Analytics API
  slug: bonusly-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-analytics-api-openapi.yml
- filename: bonusly-bonuses-api-openapi.yml
  format: yaml
  label: Bonusly Bonuses API
  slug: bonusly-bonuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-bonuses-api-openapi.yml
- filename: bonusly-company-api-openapi.yml
  format: yaml
  label: Bonusly Company API
  slug: bonusly-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-company-api-openapi.yml
- filename: bonusly-redemptions-api-openapi.yml
  format: yaml
  label: Bonusly Redemptions API
  slug: bonusly-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-redemptions-api-openapi.yml
- filename: bonusly-rewards-api-openapi.yml
  format: yaml
  label: Bonusly Rewards API
  slug: bonusly-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-rewards-api-openapi.yml
- filename: bonusly-users-api-openapi.yml
  format: yaml
  label: Bonusly Users API
  slug: bonusly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonusly/openapi/bonusly-users-api-openapi.yml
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
  domain: bonusly.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bonus.ly
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jan 26 14:30:46 2027 GMT
  host: bonusly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 09:12:23 2027 GMT
  host: docs.bonus.ly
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
- cert_expires: Feb 27 12:04:26 2027 GMT
  host: bonus.ly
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bonusly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bonusly, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bonusly
provider_slug: bonusly
slug: bonusly-domain-security
source_filename: bonusly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bonusly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:30:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.bonus.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 09:12:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bonus.ly\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:04:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bonusly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bonus.ly\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bonusly/security/bonusly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employee Recognition
- Rewards
- Employee Engagement
- Human Resources
- Company Culture
- Bonuses
- Loyalty & Incentives
---
