---
api_specs:
- filename: infinicept-adjustments-api-openapi.yml
  format: yaml
  label: Infinicept Adjustments API
  slug: infinicept-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-adjustments-api-openapi.yml
- filename: infinicept-bank-account-api-openapi.yml
  format: yaml
  label: Infinicept Bank Account API
  slug: infinicept-bank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-bank-account-api-openapi.yml
- filename: infinicept-chargebacks-api-openapi.yml
  format: yaml
  label: Infinicept Chargebacks API
  slug: infinicept-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-chargebacks-api-openapi.yml
- filename: infinicept-close-reason-api-openapi.yml
  format: yaml
  label: Infinicept Close Reason API
  slug: infinicept-close-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-close-reason-api-openapi.yml
- filename: infinicept-commands-api-openapi.yml
  format: yaml
  label: Infinicept Commands API
  slug: infinicept-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-commands-api-openapi.yml
- filename: infinicept-event-center-api-openapi.yml
  format: yaml
  label: Infinicept Event Center API
  slug: infinicept-event-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-event-center-api-openapi.yml
- filename: infinicept-funding-instructions-api-openapi.yml
  format: yaml
  label: Infinicept Funding Instructions API
  slug: infinicept-funding-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-instructions-api-openapi.yml
- filename: infinicept-funding-return-api-openapi.yml
  format: yaml
  label: Infinicept Funding Return API
  slug: infinicept-funding-return-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-funding-return-api-openapi.yml
- filename: infinicept-hold-release-reason-api-openapi.yml
  format: yaml
  label: Infinicept Hold Release Reason API
  slug: infinicept-hold-release-reason-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-hold-release-reason-api-openapi.yml
- filename: infinicept-merchant-api-openapi.yml
  format: yaml
  label: Infinicept Merchant API
  slug: infinicept-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-merchant-api-openapi.yml
- filename: infinicept-pending-deposits-api-openapi.yml
  format: yaml
  label: Infinicept Pending Deposits API
  slug: infinicept-pending-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-pending-deposits-api-openapi.yml
- filename: infinicept-reports-api-openapi.yml
  format: yaml
  label: Infinicept Reports API
  slug: infinicept-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-reports-api-openapi.yml
- filename: infinicept-risk-exception-api-openapi.yml
  format: yaml
  label: Infinicept Risk Exception API
  slug: infinicept-risk-exception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-risk-exception-api-openapi.yml
- filename: infinicept-transaction-api-openapi.yml
  format: yaml
  label: Infinicept Transaction API
  slug: infinicept-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-transaction-api-openapi.yml
- filename: infinicept-user-api-openapi.yml
  format: yaml
  label: Infinicept User API
  slug: infinicept-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-user-api-openapi.yml
- filename: infinicept-webhooks-api-openapi.yml
  format: yaml
  label: Infinicept Webhooks API
  slug: infinicept-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinicept/openapi/infinicept-webhooks-api-openapi.yml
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
  domain: infinicept.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 20 21:52:42 2027 GMT
  host: www.infinicept.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 02:50:03 2027 GMT
  host: developer.infinicept.com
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
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.infinicept.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Infinicept Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinicept, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Infinicept
provider_slug: infinicept
slug: infinicept-domain-security
source_filename: infinicept-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infinicept.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:52:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.infinicept.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:50:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.infinicept.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: infinicept.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinicept/security/infinicept-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Fintech
- Embedded Payments
- API Platform
- B2B
---
