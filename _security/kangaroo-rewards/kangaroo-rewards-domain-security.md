---
api_specs:
- filename: kangaroo-rewards-core-api-openapi.yml
  format: yaml
  label: Kangaroo Rewards Core API
  slug: kangaroo-rewards-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kangaroo-rewards/openapi/kangaroo-rewards-core-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kangaroorewards.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jan  9 03:03:18 2027 GMT
  host: www.kangaroorewards.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  9 09:59:30 2027 GMT
  host: loyalty.kangaroorewards.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 11:17:56 2027 GMT
  host: api.kangaroorewards.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kangaroo Rewards Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kangaroo Rewards, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kangaroo Rewards
provider_slug: kangaroo-rewards
slug: kangaroo-rewards-domain-security
source_filename: kangaroo-rewards-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kangaroorewards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 03:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: loyalty.kangaroorewards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 09:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kangaroorewards.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:17:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kangaroorewards.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kangaroo-rewards/security/kangaroo-rewards-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Loyalty
- Marketing
- Software-as-a-Service
- Rewards
---
