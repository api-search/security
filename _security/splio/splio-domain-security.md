---
api_specs:
- filename: TzRX9kyT
  format: yaml
  label: Splio Referral API
  slug: splio-referral-api
  spec_type: Postman
  url: https://documenter.getpostman.com/view/10206569/TzRX9kyT
- filename: splio-blacklist-api-openapi.yml
  format: yaml
  label: Splio Blacklist API
  slug: splio-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-blacklist-api-openapi.yml
- filename: splio-contact-api-openapi.yml
  format: yaml
  label: Splio Contact API
  slug: splio-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-contact-api-openapi.yml
- filename: splio-coupon-api-openapi.yml
  format: yaml
  label: Splio Coupon API
  slug: splio-coupon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-coupon-api-openapi.yml
- filename: splio-export-api-openapi.yml
  format: yaml
  label: Splio Export API
  slug: splio-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-export-api-openapi.yml
- filename: splio-fields-api-openapi.yml
  format: yaml
  label: Splio Fields API
  slug: splio-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-fields-api-openapi.yml
- filename: splio-filter-api-openapi.yml
  format: yaml
  label: Splio Filter API
  slug: splio-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-filter-api-openapi.yml
- filename: splio-general-api-openapi.yml
  format: yaml
  label: Splio General API
  slug: splio-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-general-api-openapi.yml
- filename: splio-group-api-openapi.yml
  format: yaml
  label: Splio Group API
  slug: splio-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-group-api-openapi.yml
- filename: splio-loyalty-api-openapi.yml
  format: yaml
  label: Splio Loyalty API
  slug: splio-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-loyalty-api-openapi.yml
- filename: splio-members-api-openapi.yml
  format: yaml
  label: Splio Members API
  slug: splio-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-members-api-openapi.yml
- filename: splio-one-shot-api-openapi.yml
  format: yaml
  label: Splio One Shot API
  slug: splio-one-shot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-one-shot-api-openapi.yml
- filename: splio-points-api-openapi.yml
  format: yaml
  label: Splio Points API
  slug: splio-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-points-api-openapi.yml
- filename: splio-programs-api-openapi.yml
  format: yaml
  label: Splio Programs API
  slug: splio-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-programs-api-openapi.yml
- filename: splio-reward-api-openapi.yml
  format: yaml
  label: Splio Reward API
  slug: splio-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-reward-api-openapi.yml
- filename: splio-reward-stock-and-codes-api-openapi.yml
  format: yaml
  label: Splio Reward stock and codes API
  slug: splio-reward-stock-and-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-reward-stock-and-codes-api-openapi.yml
- filename: splio-sales-data-api-openapi.yml
  format: yaml
  label: Splio Sales data API
  slug: splio-sales-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-sales-data-api-openapi.yml
- filename: splio-universe-api-openapi.yml
  format: yaml
  label: Splio Universe API
  slug: splio-universe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splio/openapi/splio-universe-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:techops@splio.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: splio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - slack
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpostman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: May 22 13:44:24 2027 GMT
  host: splio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 03:55:46 2027 GMT
  host: documenter.getpostman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.splio.com
  hsts: null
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
name: Splio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Splio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Splio
provider_slug: splio
slug: splio-domain-security
source_filename: splio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: splio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 13:44:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documenter.getpostman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:55:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.splio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: splio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:techops@splio.com\"\n  - 0 issue \"amazon.com\"\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getpostman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/splio/security/splio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing Automation
- Customer Data Platform
- Loyalty
- CRM
- Email Marketing
- SMS
- Mobile Wallet
- Retail
- E-Commerce
- Predictive AI
- Customer Engagement
- France
---
