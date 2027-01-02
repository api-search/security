---
api_specs:
- filename: truist-financial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Accounts API
  slug: truist-financial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-accounts-api-openapi.yml
- filename: truist-financial-commercial-accounts-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Accounts API
  slug: truist-financial-commercial-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-accounts-api-openapi.yml
- filename: truist-financial-commercial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Commercial Transactions API
  slug: truist-financial-commercial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-commercial-transactions-api-openapi.yml
- filename: truist-financial-transactions-api-openapi.yml
  format: yaml
  label: Truist Financial Transactions API
  slug: truist-financial-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/truist-financial-transactions-api-openapi.yml
- filename: bbandt-corp-commercial-account-balance-api-openapi.yml
  format: yaml
  label: Truist Commercial Account Balance API
  slug: truist-commercial-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-commercial-account-balance-api-openapi.yml
- filename: bbandt-corp-credit-transfers-account-list-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Account List API
  slug: truist-credit-transfers-account-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-account-list-api-openapi.yml
- filename: bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Acknowledge API
  slug: truist-credit-transfers-acknowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-acknowledge-api-openapi.yml
- filename: bbandt-corp-credit-transfers-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers API
  slug: truist-credit-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-api-openapi.yml
- filename: bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
  format: yaml
  label: Truist Credit Transfers Approval/Reject API
  slug: truist-credit-transfers-approval-reject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-credit-transfers-approval-reject-api-openapi.yml
- filename: bbandt-corp-event-notification-subscriptions-api-openapi.yml
  format: yaml
  label: Truist Event Notification Subscriptions API
  slug: truist-event-notification-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notification-subscriptions-api-openapi.yml
- filename: bbandt-corp-event-notifications-api-openapi.yml
  format: yaml
  label: Truist Event Notifications API
  slug: truist-event-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-event-notifications-api-openapi.yml
- filename: bbandt-corp-location-information-api-openapi.yml
  format: yaml
  label: Truist Location Information API
  slug: truist-location-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-location-information-api-openapi.yml
- filename: bbandt-corp-money-movement-api-openapi.yml
  format: yaml
  label: Truist Money Movement API
  slug: truist-money-movement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-money-movement-api-openapi.yml
- filename: bbandt-corp-oauth-2-0-api-openapi.yml
  format: yaml
  label: Truist OAuth 2.0 API
  slug: truist-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-oauth-2-0-api-openapi.yml
- filename: bbandt-corp-personal-information-api-openapi.yml
  format: yaml
  label: Truist Personal Information API
  slug: truist-personal-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-personal-information-api-openapi.yml
- filename: bbandt-corp-recipients-api-openapi.yml
  format: yaml
  label: Truist Recipients API
  slug: truist-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-recipients-api-openapi.yml
- filename: bbandt-corp-user-consent-api-openapi.yml
  format: yaml
  label: Truist User Consent API
  slug: truist-user-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truist-financial/openapi/bbandt-corp-user-consent-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "entrust.net"
  - 0 contactemail "ccs_certificate_services@truist.com"
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: truist.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: site.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.truist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: developer.truist.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:01:01 2027 GMT
  host: truist-1132.my.site.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truist Financial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truist Financial, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Truist Financial
provider_slug: truist-financial
slug: truist-financial-domain-security
source_filename: truist-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.truist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.truist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\n- host: truist-1132.my.site.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:01:01 2027 GMT\n  hsts: null\ndomains:\n- domain: truist.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"entrust.net\"\n  - 0 contactemail \"ccs_certificate_services@truist.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: site.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truist-financial/security/truist-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Financial Services
- Open Banking
- Commercial Banking
- Consumer Banking
- Payments
- Account
- Transaction
- Fortune 500
- Truist
- BB&T
---
