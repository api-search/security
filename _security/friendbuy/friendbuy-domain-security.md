---
api_specs:
- filename: friendbuy-analytics-api-openapi.yml
  format: yaml
  label: Friendbuy Analytics API
  slug: friendbuy-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-analytics-api-openapi.yml
- filename: friendbuy-authorization-api-openapi.yml
  format: yaml
  label: Friendbuy Authorization API
  slug: friendbuy-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-authorization-api-openapi.yml
- filename: friendbuy-customers-api-openapi.yml
  format: yaml
  label: Friendbuy Customers API
  slug: friendbuy-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-customers-api-openapi.yml
- filename: friendbuy-events-api-openapi.yml
  format: yaml
  label: Friendbuy Events API
  slug: friendbuy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-events-api-openapi.yml
- filename: friendbuy-management-api-openapi.yml
  format: yaml
  label: Friendbuy Management API
  slug: friendbuy-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-management-api-openapi.yml
- filename: friendbuy-referrals-api-openapi.yml
  format: yaml
  label: Friendbuy Referrals API
  slug: friendbuy-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-referrals-api-openapi.yml
- filename: friendbuy-rewards-loyalty-api-openapi.yml
  format: yaml
  label: Friendbuy Rewards & Loyalty API
  slug: friendbuy-rewards-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/friendbuy/openapi/friendbuy-rewards-loyalty-api-openapi.yml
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
  domain: friendbuy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fbot.me
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  8 01:12:13 2027 GMT
  host: friendbuy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developers.friendbuy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: mapi.fbot.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Friendbuy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Friendbuy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Friendbuy
provider_slug: friendbuy
slug: friendbuy-domain-security
source_filename: friendbuy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: friendbuy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 01:12:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.friendbuy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: false\n- host: mapi.fbot.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: friendbuy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fbot.me\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/friendbuy/security/friendbuy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Referral Marketing
- Loyalty
- Rewards
- E-Commerce
- Marketing
- Advocacy
- Loyalty & Incentives
---
