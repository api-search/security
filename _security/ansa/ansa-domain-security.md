---
api_specs:
- filename: ansa-add-incentive-api-openapi.yml
  format: yaml
  label: Ansa Add Incentive API
  slug: ansa-add-incentive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-add-incentive-api-openapi.yml
- filename: ansa-customer-segments-api-openapi.yml
  format: yaml
  label: Ansa Customer Segments API
  slug: ansa-customer-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-customer-segments-api-openapi.yml
- filename: ansa-customers-api-openapi.yml
  format: yaml
  label: Ansa Customers API
  slug: ansa-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-customers-api-openapi.yml
- filename: ansa-initialize-payment-session-api-openapi.yml
  format: yaml
  label: Ansa Initialize Payment Session API
  slug: ansa-initialize-payment-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-initialize-payment-session-api-openapi.yml
- filename: ansa-merchants-api-openapi.yml
  format: yaml
  label: Ansa Merchants API
  slug: ansa-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-merchants-api-openapi.yml
- filename: ansa-refunds-api-openapi.yml
  format: yaml
  label: Ansa Refunds API
  slug: ansa-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-refunds-api-openapi.yml
- filename: ansa-transactions-api-openapi.yml
  format: yaml
  label: Ansa Transactions API
  slug: ansa-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansa/openapi/ansa-transactions-api-openapi.yml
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
  domain: ansa.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getansa.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 10 06:09:41 2027 GMT
  host: www.ansa.dev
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
- cert_expires: Jan 29 21:25:04 2027 GMT
  host: docs.ansa.dev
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
- cert_expires: May 31 01:28:36 2027 GMT
  host: api.getansa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ansa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ansa, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ansa
provider_slug: ansa
slug: ansa-domain-security
source_filename: ansa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ansa.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:09:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ansa.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:25:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getansa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 01:28:36 2027 GMT\n  hsts: null\ndomains:\n- domain: ansa.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: getansa.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ansa/security/ansa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Stored Value
- Digital Wallet
- Loyalty
- Incentives
- Loyalty & Incentives
---
