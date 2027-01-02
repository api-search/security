---
api_specs:
- filename: afriexapp-com-balance-api-openapi.yml
  format: yaml
  label: Afriex Balance API
  slug: afriexapp-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-balance-api-openapi.yml
- filename: afriexapp-com-checkout-sessions-api-openapi.yml
  format: yaml
  label: Afriex Checkout Sessions API
  slug: afriexapp-com-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-checkout-sessions-api-openapi.yml
- filename: afriexapp-com-customers-api-openapi.yml
  format: yaml
  label: Afriex Customers API
  slug: afriexapp-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-customers-api-openapi.yml
- filename: afriexapp-com-marketplace-api-openapi.yml
  format: yaml
  label: Afriex Marketplace API
  slug: afriexapp-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-marketplace-api-openapi.yml
- filename: afriexapp-com-media-api-openapi.yml
  format: yaml
  label: Afriex Media API
  slug: afriexapp-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-media-api-openapi.yml
- filename: afriexapp-com-payment-batches-api-openapi.yml
  format: yaml
  label: Afriex Payment Batches API
  slug: afriexapp-com-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-payment-batches-api-openapi.yml
- filename: afriexapp-com-payment-methods-api-openapi.yml
  format: yaml
  label: Afriex Payment Methods API
  slug: afriexapp-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-payment-methods-api-openapi.yml
- filename: afriexapp-com-rates-api-openapi.yml
  format: yaml
  label: Afriex Rates API
  slug: afriexapp-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-rates-api-openapi.yml
- filename: afriexapp-com-sandbox-helpers-api-openapi.yml
  format: yaml
  label: Afriex Sandbox helpers API
  slug: afriexapp-com-sandbox-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-sandbox-helpers-api-openapi.yml
- filename: afriexapp-com-sme-registration-api-openapi.yml
  format: yaml
  label: Afriex SME Registration API
  slug: afriexapp-com-sme-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-sme-registration-api-openapi.yml
- filename: afriexapp-com-transactions-api-openapi.yml
  format: yaml
  label: Afriex Transactions API
  slug: afriexapp-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-transactions-api-openapi.yml
- filename: afriexapp-com-webhooks-api-openapi.yml
  format: yaml
  label: Afriex Webhooks API
  slug: afriexapp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-webhooks-api-openapi.yml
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
  domain: afriexapp.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: afriex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 25 03:23:49 2027 GMT
  host: www.afriexapp.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 22:57:31 2027 GMT
  host: docs.afriex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 02:43:25 2027 GMT
  host: api.afriex.com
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
name: Afriex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Afriex, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Afriex
provider_slug: afriexapp-com
slug: afriexapp-com-domain-security
source_filename: afriexapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.afriexapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 03:23:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.afriex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:57:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.afriex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:43:25 2027 GMT\n  hsts: null\ndomains:\n- domain: afriexapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: afriex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/afriexapp-com/security/afriexapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Cross-border Transfers
- FX Management
- Local Bank Accounts
- Programmable Payouts
- Fintech Infrastructure
---
