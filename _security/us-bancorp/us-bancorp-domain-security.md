---
api_specs:
- filename: us-bancorp-accounts-api-openapi.yml
  format: yaml
  label: US Bancorp Accounts API
  slug: us-bancorp-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-accounts-api-openapi.yml
- filename: us-bancorp-balances-api-openapi.yml
  format: yaml
  label: US Bancorp Balances API
  slug: us-bancorp-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-balances-api-openapi.yml
- filename: us-bancorp-credit-transfers-api-openapi.yml
  format: yaml
  label: US Bancorp Credit Transfers API
  slug: us-bancorp-credit-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-credit-transfers-api-openapi.yml
- filename: us-bancorp-exception-history-api-openapi.yml
  format: yaml
  label: US Bancorp Exception History API
  slug: us-bancorp-exception-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-exception-history-api-openapi.yml
- filename: us-bancorp-exceptions-api-openapi.yml
  format: yaml
  label: US Bancorp Exceptions API
  slug: us-bancorp-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-exceptions-api-openapi.yml
- filename: us-bancorp-push-to-card-payments-api-openapi.yml
  format: yaml
  label: US Bancorp Push to Card Payments API
  slug: us-bancorp-push-to-card-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-push-to-card-payments-api-openapi.yml
- filename: us-bancorp-request-for-payment-api-openapi.yml
  format: yaml
  label: US Bancorp Request for Payment API
  slug: us-bancorp-request-for-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-request-for-payment-api-openapi.yml
- filename: us-bancorp-rtp-eligibility-api-openapi.yml
  format: yaml
  label: US Bancorp RTP Eligibility API
  slug: us-bancorp-rtp-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-rtp-eligibility-api-openapi.yml
- filename: us-bancorp-transactions-api-openapi.yml
  format: yaml
  label: US Bancorp Transactions API
  slug: us-bancorp-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-bancorp/openapi/us-bancorp-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=34598d5fd7c7c32362dbd871f3557ebac0d69f11f52eca62212aa083919dd593"
  - 0 issue "entrust.net"
  - 0 issuewild ";"
  - 0 iodef "mailto:domainadmin@usbank.com"
  - 0 iodef "mailto:certificateservicesshared@usbank.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usbank.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - twilio
  - webex
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: www.usbank.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: developer.usbank.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: api.usbank.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US Bancorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Bancorp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: US Bancorp
provider_slug: us-bancorp
slug: us-bancorp-domain-security
source_filename: us-bancorp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usbank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: developer.usbank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.usbank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usbank.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=34598d5fd7c7c32362dbd871f3557ebac0d69f11f52eca62212aa083919dd593\"\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:domainadmin@usbank.com\"\n  - 0 iodef \"mailto:certificateservicesshared@usbank.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-bancorp/security/us-bancorp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Finance
- Fortune 500
- Corporate Banking
- Payments
- Open Banking
- Treasury Management
- Consumer Banking
---
