---
api_specs:
- filename: avaloq-accounts-api-openapi.yml
  format: yaml
  label: Avaloq Accounts API
  slug: avaloq-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avaloq/openapi/avaloq-accounts-api-openapi.yml
- filename: avaloq-customers-api-openapi.yml
  format: yaml
  label: Avaloq Customers API
  slug: avaloq-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avaloq/openapi/avaloq-customers-api-openapi.yml
- filename: avaloq-payment-status-api-openapi.yml
  format: yaml
  label: Avaloq Payment Status API
  slug: avaloq-payment-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avaloq/openapi/avaloq-payment-status-api-openapi.yml
- filename: avaloq-payments-api-openapi.yml
  format: yaml
  label: Avaloq Payments API
  slug: avaloq-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avaloq/openapi/avaloq-payments-api-openapi.yml
- filename: avaloq-transactions-api-openapi.yml
  format: yaml
  label: Avaloq Transactions API
  slug: avaloq-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avaloq/openapi/avaloq-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: avaloq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - twilio
hosts:
- host: developer.avaloq.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  7 13:42:51 2027 GMT
  host: www.avaloq.com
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
- host: api.avaloq.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Avaloq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avaloq, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Avaloq
provider_slug: avaloq
slug: avaloq-domain-security
source_filename: avaloq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.avaloq.com\n  https_record:\n    present: false\n  https: false\n- host: www.avaloq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:42:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.avaloq.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: avaloq.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avaloq/security/avaloq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Digital Banking
- Financial Services
- Fintech
- Payments
- Wealth Management
---
